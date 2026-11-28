# Lab 1: Cognito + JWT authorizer + Runtime

Goal: deploy a runtime with a JWT authorizer, call it with a valid token, then break the call several ways and record the exact errors.
Status: run end to end on 2026-11-28 with AgentCore CLI 1.3.0 in `us-east-1`. The results tables below are real observations.
Time: about 65 minutes. Region used below: `us-east-1`. Source: [runtime-oauth](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-oauth.html). Commands were copied from that page. If one fails, read the page, because the CLI changes often.

## Prerequisites
- AWS CLI (latest), `jq`, `python3`, `uv`, Node.js 20.12 or later, and the AgentCore CLI: `npm install -g @aws/agentcore`, then `agentcore --version`. Setup details: [Get started with Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-get-started-cli.html).
- Work inside `lab-workdir/` at the repo root (it is git-ignored). Never commit the project's `.env.local` or tokens.
- Your principal can create Cognito, IAM service-linked roles, and AgentCore runtimes. The creating role needs `iam:CreateServiceLinkedRole` for `runtime-identity.bedrock-agentcore.amazonaws.com`.
- Model access for the sample agent (Strands uses a Bedrock model by default). If the agent call fails on model access, enable the model in Bedrock. The auth tests still prove the authorizer works.

## Step 1: project
```bash
agentcore create --name OAuthAgentProject --template empty --skip-git
cd OAuthAgentProject
```
CLI 1.3.0 note: `--skip-git` avoids a nested git repo inside `lab-workdir/`. The `empty` template has no agent and no runtime.

## Step 2: Cognito pool, client, user, token
Save as `setup_cognito.sh`:
```bash
#!/bin/bash
export POOL_ID=$(aws cognito-idp create-user-pool --pool-name "MyUserPool" \
  --policies '{"PasswordPolicy":{"MinimumLength":8}}' --region $REGION | jq -r '.UserPool.Id')
export CLIENT_ID=$(aws cognito-idp create-user-pool-client --user-pool-id $POOL_ID \
  --client-name "MyClient" --no-generate-secret \
  --explicit-auth-flows "ALLOW_USER_PASSWORD_AUTH" "ALLOW_REFRESH_TOKEN_AUTH" \
  --region $REGION | jq -r '.UserPoolClient.ClientId')
aws cognito-idp admin-create-user --user-pool-id $POOL_ID --username $USERNAME \
  --region $REGION --message-action SUPPRESS > /dev/null
aws cognito-idp admin-set-user-password --user-pool-id $POOL_ID --username $USERNAME \
  --password $PASSWORD --region $REGION --permanent > /dev/null
export BEARER_TOKEN=$(aws cognito-idp initiate-auth --client-id "$CLIENT_ID" \
  --auth-flow USER_PASSWORD_AUTH --auth-parameters USERNAME=$USERNAME,PASSWORD=$PASSWORD \
  --region $REGION | jq -r '.AuthenticationResult.AccessToken')
echo "Pool id: $POOL_ID"
echo "Discovery URL: https://cognito-idp.$REGION.amazonaws.com/$POOL_ID/.well-known/openid-configuration"
echo "Client ID: $CLIENT_ID"
```
Run (do not print the token):
```bash
export REGION=us-east-1 USERNAME=labuser PASSWORD='ChangeMe-12345'
source setup_cognito.sh
```
Decode the token (see note 03) and fill the table:

| Claim | Value |
|-------|-------|
| `iss` | `https://cognito-idp.us-east-1.amazonaws.com/<pool id>` (equals the `issuer` in the discovery document) |
| `client_id` | `<client id>` |
| `aud` present? | **No** |
| `scope` | `aws.cognito.signin.user.admin` |
| `token_use` | `access` |

Also observed: `alg` RS256, lifetime 3600 seconds. Tip: write the script so it saves the token to a `chmod 600` file instead of exporting it, because each tool call may be a new shell.

## Step 3: runtime with JWT authorizer
```bash
agentcore add runtime \
  --name OAuthAgent --language python --protocol HTTP \
  --authorizer-type CUSTOM_JWT \
  --authorizer-configuration \
  "{\"customJwtAuthorizer\":{\"discoveryUrl\":\"https://cognito-idp.$REGION.amazonaws.com/$POOL_ID/.well-known/openid-configuration\",\"allowedClients\":[\"$CLIENT_ID\"]}}" \
  --request-header-allowlist Authorization --tags Project=agentcore-study
```
CLI 1.3.0 accepted this authorizer JSON as written and `--tags` works. The command creates `app/OAuthAgent/` with only a README, so write two files there:
- `pyproject.toml` with `bedrock-agentcore >= 1.18.1, < 2.0.0` and `aws-opentelemetry-distro ~= 0.21.0` (the README in that folder shows the exact form). `uv init` is not needed.
- `main.py`. The lab run used a minimal `BedrockAgentCoreApp` entrypoint that echoes the prompt and returns the names (not values) of the token claims. This needs no model access, so the auth tests do not depend on Bedrock. You can use the Strands `main.py` from the runtime-oauth page instead.

Then:
```bash
agentcore build
agentcore deploy --skip-bootstrap    # see the note below
agentcore status --json              # copy the runtime "arn"
```
- `agentcore deploy` uses CDK. `--skip-bootstrap` stops it from checking or changing the account's `CDKToolkit` stack. It worked in an account with an old (2022) bootstrap stack.
- The first deploy printed "enabling CloudWatch Transaction Search". That is an account-level setting the CLI changes for you. A later deploy said the status was still `PENDING`. Check it if you care about what the lab changes in the account.

## Step 4: invoke (the happy path)
```bash
export AGENT_ARN="<runtime arn>"
export ESCAPED_AGENT_ARN=$(echo -n "$AGENT_ARN" | jq -sRr '@uri')
export SESSION_ID=$(python3 -c "import uuid; print(uuid.uuid4())")
export INVOKE_URL="https://bedrock-agentcore.$REGION.amazonaws.com/runtimes/${ESCAPED_AGENT_ARN}/invocations?qualifier=DEFAULT"
export TOKEN=$BEARER_TOKEN
curl -s -i -X POST "$INVOKE_URL" \
  -H "Authorization: Bearer ${TOKEN}" -H "Content-Type: application/json" \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Session-Id: ${SESSION_ID}" \
  -d '{"prompt": "hello what is 1+1?"}'
```
Expect 200. The session ID header needs a long enough value. A UUID worked. Observed: **200**, and the agent saw these claim names because `Authorization` is in the allowlist: `acr, amr, auth_time, client_id, event_id, exp, iat, iss, jti, origin_jti, scope, sub, token_use, username`.

## Step 5: break it and record the exact response
Fill this table with the status code and body text you see. Use `curl -s -i` and keep the first 15 lines.

| Test | How | Status | Body / headers (short) | Cause in your words |
|------|-----|--------|------------------------|---------------------|
| A. No token | Drop the `Authorization` header | 401 | `x-amzn-errortype: MissingAuthenticationTokenException`, `www-authenticate: Bearer resource_metadata="https://bedrock-agentcore.us-east-1.amazonaws.com/runtimes/<escaped arn>/invocations/.well-known/oauth-protected-resource?qualifier=DEFAULT"`. Body: `{"jsonrpc":"2.0","error":{"code":-32001,"message":"Missing Authentication Token"}}` | No bearer token, so the authorizer answers with the protected resource metadata URL |
| B. Tampered token (payload) | Change one character in the middle of the token | **403** | `AccessDeniedException`. Body: `{"message":"OAuth authorization failed: Failed to parse token"}` | The payload no longer decodes, so the token cannot be parsed. This is a 403, not a 401 |
| B2. Tampered token (signature) | Change one character inside the signature part | 401 | `UnrecognizedClientException`. `{"jsonrpc":"2.0","error":{"code":-32001,"message":"Invalid Signature for bearerToken"}}` | Token parses, signature check fails |
| C. Wrong client | Second app client (`lab-client-2`) in the same pool, token from it | 401 | `UnrecognizedClientException`. `Claim 'client_id' value mismatch with configuration.` | `client_id` is not in `allowedClients` |
| D. Wrong audience | Redeploy with `allowedAudience:["not-my-api"]` added, original token | 401 | `UnrecognizedClientException`. `Claim 'aud' value mismatch with configuration.` | The Cognito access token has no `aud`, so an audience rule can never match it |
| E. Wrong scope | Redeploy with `allowedScopes:["does.not.exist"]` (audience rule removed) | 401 | `UnrecognizedClientException`. `Authorization denied`. The `www-authenticate` header adds `scope="does.not.exist"` | None of the token scopes match. The message is less specific than for client and audience |
| F. Right scope (bonus) | `allowedScopes:["aws.cognito.signin.user.admin"]` | 200 | Normal response | At least one token scope matches |
| G. Empty bearer (accidental) | Header `Authorization: Bearer ` with no token | 403 | `AccessDeniedException`: `Authorization header requires 'Credential' parameter. Authorization header requires 'Signature' parameter...` | The malformed header is not handled as a JWT. The message is the SigV4 one |
| H. Expired token | Not run. Access tokens last 3600 seconds | | | |

Pattern: the authorizer returns 401 with `UnrecognizedClientException` and JSON-RPC code `-32001` for missing token, bad signature and claim mismatches. Tokens that cannot be parsed get 403 `AccessDeniedException`. Tests A, B2, C, D and E return a `www-authenticate` header.

For D: the Cognito access token has no `aud`, so this tests the trap in note 03. Result: 401, `Claim 'aud' value mismatch with configuration.` Fixed back to `allowedClients` only: 200 again, and the `lab-client-2` token still gets 401.

Each config change needed `agentcore deploy --skip-bootstrap` (about 1 to 2 minutes). Edit `authorizerConfiguration` in `agentcore/agentcore.json` (for example with `jq`), then deploy.

## Step 6 (optional, 10 minutes): read claims in the agent
Follow Step 7 of the runtime-oauth page to log the decoded claims (needs the `Authorization` header allowlist, which you already set). Look at the CloudWatch log group of the runtime.

## Review questions
1. Which single config field made test C fail? Answer: `allowedClients` (message names `client_id`).
2. Why does test D fail with an access token? Answer: the token has no `aud` claim, so `Claim 'aud' value mismatch`.
3. Which fields are checked together when you set more than one? Answer: all of them (docs). Observed in D and E: one failing field is enough for a 401. A test with two fields where one passes and one fails was done implicitly (client passes, audience or scope fails).

## Cleanup checklist
Tested order (all verified with list calls on 2026-11-28):
- [x] `agentcore remove all --yes`, then `agentcore deploy --yes --skip-bootstrap`. The second command deletes the stack. Confirm: `aws bedrock-agentcore-control list-agent-runtimes` is empty, and `aws cloudformation list-stacks` shows `AgentCore-OAuthAgentProject-default` as `DELETE_COMPLETE`
- [x] Delete the Cognito pool by its exact ID: `aws cognito-idp delete-user-pool --user-pool-id $POOL_ID --region $REGION`. Deleting the pool also deletes its clients and users. In an account with other pools, list pools afterwards and check that only yours is gone
- [x] The stack held only an IAM execution role, its policy and the runtime. Confirm no IAM role with `OAuthAgent` in its name remains
- [x] No ECR repo is created for the default direct code (CodeZip) build
- [x] Do not delete a `CDKToolkit` stack that existed before the lab
- [ ] Not reverted: the CloudWatch Transaction Search setting the CLI enabled. Decide yourself whether to turn it off
- [ ] Delete `lab-workdir/token*.txt` when you are done (git-ignored, mode 600)
