# Cheat sheet (fill in as you study)

One page. Write answers from memory first, then check the notes. Prefilled lines come from verified docs. Empty ones are yours.

## 1. The four questions
| Question | Mechanism |
|----------|-----------|
| Who is the agent? | |
| Who may call it? | |
| What may it call? | |
| Who did what? | |

## 2. JWT authorizer fields to claims
| Field | Claim | Cognito access token has it? | Cognito ID token has it? |
|-------|-------|:-:|:-:|
| `discoveryUrl` | `iss` | | |
| `allowedClients` | `client_id` | | |
| `allowedAudience` | `aud` | | |
| `allowedScopes` | `scope` | | |
| custom claim | | | |

Rule: if more than one is set, ______ of them must pass. A runtime supports ______ or ______, not both.

## 3. Token APIs
| API | When | Verified? |
|-----|------|-----------|
| `GetWorkloadAccessToken` | | |
| `GetWorkloadAccessTokenForJWT` | | |
| `GetWorkloadAccessTokenForUserId` | | |

Who cannot call them directly: ______________________________

## 4. IAM snippets I must be able to write without looking
- Four ARNs for `GetResourceOauth2Token`:
  1. ______ 2. ______ 3. ______ 4. ______
- Deny the user-ID token path: ______________________________
- Deny the user-ID invoke header: ______________________________
- Tag condition for workload identities: ______________________________
- Runtime resource policy (Allow role X, Deny others): ______________________________
- Trust policy conditions for confused deputy: ______________________________

## 5. Commands
| Task | Command |
|------|---------|
| Create workload identity | `aws bedrock-agentcore-control create-workload-identity --name NAME` |
| List workload identities | `aws bedrock-agentcore-control list-workload-identities` |
| Delete workload identity | `aws bedrock-agentcore-control delete-workload-identity --name NAME` |
| Add tags | `aws bedrock-agentcore-control tag-resource --resource-arn ARN --tags Team=blue` (or `--tags Team=red` on `create-workload-identity`) |
| Get workload token | `aws bedrock-agentcore get-workload-access-token --workload-name NAME` |
| Cognito token | `aws cognito-idp initiate-auth --auth-flow USER_PASSWORD_AUTH ...` |
| Decode token | |
| Deploy JWT runtime | `agentcore add runtime ... --authorizer-type CUSTOM_JWT --authorizer-configuration '...'` then `agentcore build` and `agentcore deploy` |
| Look up CloudTrail events | |
| Create metric filter and alarm | |

## 6. Errors I have seen (fill from Labs 1 to 5)
| Status / message | Cause | Fix |
|------------------|-------|-----|
| 401 `MissingAuthenticationTokenException`, "Missing Authentication Token", header `www-authenticate: Bearer resource_metadata=...` | No `Authorization: Bearer` header | Send the bearer token |
| 401 `UnrecognizedClientException`, "Claim 'client_id' value mismatch with configuration." | Token from a client that is not in `allowedClients` | Use the right app client, or add it |
| 401 "Claim 'aud' value mismatch with configuration." | `allowedAudience` set, but a Cognito access token has no `aud` | Use `allowedClients` for access tokens, or send an ID token |
| 401 "Authorization denied" (header adds `scope="..."`) | `allowedScopes` has no scope that the token carries | Compare the token `scope` with the rule |
| 401 "Invalid Signature for bearerToken" | Signature changed or token from another issuer | Get a fresh token from the right pool |
| 403 `AccessDeniedException`, "OAuth authorization failed: Failed to parse token" | Token cannot be parsed (payload changed or garbled) | Send an intact token |
| 403, "Authorization header requires 'Credential' parameter..." | Empty `Bearer ` header, handled like a SigV4 request | Send a real token |
| `AccessDeniedException` ... `GetWorkloadAccessToken` on `.../workload-identity/NAME` because no identity-based policy allows it | Role policy does not name that identity | Add the identity ARN |
| `AccessDeniedException` ... on resource `.../workload-identity-directory/default` | Tag condition applied to the directory ARN, which has no tag | Put the directory in its own statement without the condition. `TagResource` needs it too |
| `ValidationException` "WorkloadIdentity is linked to a service and cannot retrieve an access token by the caller" | Your code called the token API on a Runtime-managed identity | Use an identity you created |
| `AccessDeniedException` ... "with an explicit deny" | A Deny statement matched | Remove or narrow the Deny |
| `AccessDeniedException` on `GetResourceApiKey`, resource is a provider, identity, directory or vault ARN | One of the four ARNs is missing from the role policy | Add all four. The error names the next missing one |
| `AccessDeniedException` on `secretsmanager:GetSecretValue` with all four ARNs allowed | The role could not read the provider's secret (observed with an API key provider) | Allow `secretsmanager:GetSecretValue` on that secret (verify in docs) |

## 7. Detection
- Metric namespace: ______ Metric for token failures: ______
- Spans log group: ______ Application log `service_name`: ______
- CloudTrail events confirmed in my account: ______________________________
- Events NOT in CloudTrail (use another source): ______________________________

## 8. Exam-day order of work
1. Note region, account, resource names.
2. Read all tasks. Mark the easy ones.
3. Decode tokens before changing authorizers.
4. Test after each change. Record before and after status codes.
5. Leave 10 minutes to recheck tags and policies.

## 9. My slowest steps (from the dry run)
| Step | Time | Practice plan |
|------|------|---------------|
| | | |
