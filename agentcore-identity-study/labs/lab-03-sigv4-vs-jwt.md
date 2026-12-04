# Lab 3: SigV4 path versus JWT path (objective 2)

Goal: run one runtime with IAM (SigV4) auth and one with JWT auth, scope each, and prove a runtime cannot use both.
Time: about 75 minutes. Sources: [runtime-oauth](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-oauth.html), [inbound-jwt-authorizer](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/inbound-jwt-authorizer.html), [resource-based-policies](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/resource-based-policies.html).

Reuse the project and Cognito pool from Lab 1 if you still have them. Rebuild them if you cleaned up.

## Part A: SigV4 runtime
1. Add a second runtime with the default IAM authorizer. Use `agentcore add runtime --help` to see the flag for the authorizer type (the Lab 1 command used `--authorizer-type CUSTOM_JWT`; check the allowed values for the IAM option). Deploy.
2. Invoke with a SigV4-signed request. Easiest with Python and boto3 (confirm the client and operation names in the SDK docs):
   ```python
   import boto3, json, uuid
   c = boto3.client("bedrock-agentcore", region_name="us-east-1")
   r = c.invoke_agent_runtime(
       agentRuntimeArn="<runtime arn>",
       runtimeSessionId=str(uuid.uuid4()),
       payload=json.dumps({"prompt": "hi"}).encode())
   print(r["ResponseMetadata"]["HTTPStatusCode"])
   ```
3. Make the IAM policy for the caller as tight as possible: only `bedrock-agentcore:InvokeAgentRuntime` on this runtime ARN.

## Part B: tests

| Test | Expected | Observed (status and message) |
|------|----------|-------------------------------|
| Caller role with the scoped Allow | success | First attempt with an Allow on the runtime ARN only: `AccessDeniedException` on `.../runtime/<id>/runtime-endpoint/DEFAULT`. The call is authorized against the runtime ARN **and** the endpoint ARN. With both listed: 200 |
| Caller with no `InvokeAgentRuntime` permission | AccessDenied | `AccessDeniedException`: not authorized to perform `bedrock-agentcore:InvokeAgentRuntime` on `.../runtime/<id>`, no identity-based policy allows it |
| Caller allowed on runtime X, calling runtime Y | AccessDenied | |
| Send a Cognito bearer token to the SigV4 runtime | rejected (record how) | 403 `AccessDeniedException`: `Authorization method mismatch. The agent is configured for a different authorization method than what was used in your request... (OAuth or SigV4)` |
| Send a SigV4 signed request to the JWT runtime from Lab 1 | rejected (record how) | The admin IAM user: the same `Authorization method mismatch`. A role with no policy for that runtime: denied by IAM first (`not authorized to perform InvokeAgentRuntime`). So IAM is checked first, then the authorizer type |
| Same caller with the `X-Amzn-Bedrock-AgentCore-Runtime-User-Id` header but only `InvokeAgentRuntime` allowed | AccessDenied for `InvokeAgentRuntimeForUser` (verify) | Confirmed. CLI flag is `--runtime-user-id`. `AccessDeniedException` on `bedrock-agentcore:InvokeAgentRuntimeForUser`, no identity-based policy allows it. With that action added: 200 |
| Add Deny `InvokeAgentRuntimeForUser` on `runtime/*` | still denied with header, normal invoke works | Header call denied "with an explicit deny" although the Allow was attached. Normal invoke still 200 |

To send the user-ID header with curl you need SigV4 signing: `curl --aws-sigv4 "aws:amz:$REGION:bedrock-agentcore" --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" -H "x-amz-security-token: $AWS_SESSION_TOKEN" ...`. Adjust for the invoke URL from Lab 1. If this is awkward, use the SDK (look for a `runtimeUserId` parameter, which the docs mention in the CloudTrail guidance).

## Part C: resource-based policy
Pattern from the runtime-oauth page: Allow one role, Deny every other principal.
```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "AllowOnlyRoleX", "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::ACCOUNT:role/ROLE_X" },
      "Action": "bedrock-agentcore:InvokeAgentRuntime",
      "Resource": "arn:aws:bedrock-agentcore:REGION:ACCOUNT:runtime/RUNTIME_ID" },
    { "Sid": "DenyOthers", "Effect": "Deny",
      "Principal": { "AWS": "*" },
      "Action": "bedrock-agentcore:InvokeAgentRuntime",
      "Resource": "arn:aws:bedrock-agentcore:REGION:ACCOUNT:runtime/RUNTIME_ID",
      "Condition": { "ArnNotEquals": { "aws:PrincipalArn": "arn:aws:iam::ACCOUNT:role/ROLE_X" } } }
  ]
}
```
Apply it with the AgentCore API for resource policies (find the command: `aws bedrock-agentcore-control help | grep -i resource-policy`).

### Observed in Part C (2026-12-01)
Commands: `aws bedrock-agentcore-control put-resource-policy --resource-arn ARN --policy file://rbp.json`, plus `get-resource-policy` and `delete-resource-policy`.
- First attempt listed the runtime ARN and the endpoint ARN in each statement: `ValidationException`: `Policy statement block must contain exactly one resource ARN that matches the provided resource ARN`. A resource policy statement names the runtime ARN only. Nothing was applied, and an admin invoke still returned 200.
- With one runtime ARN per statement (Allow the caller role, Deny everyone else with `ArnNotEquals aws:PrincipalArn`):
  - the allowed role: 200
  - the admin IAM user in the same account: denied `with an explicit deny in a resource-based policy`
  - a role with no policy: denied, same message
- A Deny in a resource policy blocks every other principal, including admins. Remove it with `delete-resource-policy` (the control plane call is not blocked). Test role X, another admin role, and root-like admin. Record who is blocked. Note that a Deny also blocks other roles in the same account.

## Part D: scoped JWT
On the JWT runtime from Lab 1, use more than client checking:
1. Add `allowedScopes` with a scope your token really has. Expect 200.
2. Add a custom claim rule. Example for a Cognito group (confirm the exact JSON shape in the [CustomJWTAuthorizerConfiguration API reference](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CustomJWTAuthorizerConfiguration.html)): claim `cognito:groups`, type `STRING_ARRAY`, operator `CONTAINS`, value `agents`.
   - Create the group and add the user: `aws cognito-idp create-group` and `admin-add-user-to-group`.
   - Get a new token. Does it contain `cognito:groups`? Test with and without membership.
3. Record which combination of settings you used and what failed first.

### Observed in Part D (2026-12-03)
Custom claim rule in the authorizer (CLI 1.3.0 and the API accepted it as written):
```json
"customClaims":[{"inboundTokenClaimName":"cognito:groups","inboundTokenClaimValueType":"STRING_ARRAY",
 "authorizingClaimMatchValue":{"claimMatchOperator":"CONTAINS","claimMatchValue":{"matchValueString":"agents"}}}]
```
| Token | Result |
|---|---|
| Issued before the user joined the group (no `cognito:groups` claim) | 401 `UnrecognizedClientException`, `Authorization denied` (same vague message as a wrong scope) |
| The same old token after the user joined the group | still 401. Claims are fixed when the token is issued |
| A new token after joining (`cognito:groups` = `agents`) | 200. The agent saw the claim name `cognito:groups` |

So a Cognito access token does carry `cognito:groups` once the user is in a group, and a group change needs a **new token**.

## Part E: the "one authorizer type" rule
Try to update the JWT runtime to IAM auth (or the reverse) using the update API or a redeploy. Record whether it is allowed in place, and what the docs say: "An AgentCore Runtime can support either IAM SigV4 or JWT Bearer Token based inbound auth, but not both simultaneously."

### Observed in Part E (2026-12-03)
Switching in place works in both directions (same ARN, stack `UPDATE_COMPLETE`), with two conditions I hit as errors:
- **A resource policy blocks it.** `SigV4Agent` to JWT failed with: `Cannot modify authorizerConfiguration for agent because a resource policy is attached. Remove the resource policy before updating authorizerConfiguration, or create a new agent with the desired authorizerConfiguration.` After `delete-resource-policy`, the same change worked.
- **The header allowlist is JWT-only.** JWT to IAM while keeping `requestHeaderAllowlist: [Authorization]` failed with: `Authorization header can be specified in requestHeaderAllowlist only when runtime is set up with customJwtAuthorizer for OAuth based authorization.` Removing both the authorizer configuration and the allowlist worked, and the runtime's `authorizerConfiguration` became null.
- After a switch only the new method works: a bearer token to the former SigV4 runtime gave 200, and an admin SigV4 call to it gave `Authorization method mismatch`.
- Exam point: removing only the authorizer config from the project left the old JWT authorizer in place. Set `authorizerType` and drop the config and the allowlist together.

## Cleanup checklist
- [x] Both runtimes deleted
- [x] Cognito group, user, pool deleted
- [x] Test IAM roles and policies deleted
- [x] Resource-based policy removed (it goes away with the runtime, confirm)

All items run and verified with list calls on 2026-12-04. Resources that predate the labs were left in place.
