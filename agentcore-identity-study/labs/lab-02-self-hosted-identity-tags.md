# Lab 2: Self-hosted workload identity + tag-based access (objective 1)

Goal: create a workload identity for a self-hosted agent, fetch a workload access token, and restrict access with tags.
Time: about 90 minutes. Sources: [creating-agent-identities](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/creating-agent-identities.html), [identity-tagging](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity-tagging.html), [get-workload-access-token](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/get-workload-access-token.html), [scope-credential-provider-access](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/scope-credential-provider-access.html).

Self-hosted here means your laptop or an EC2 instance with an IAM role. A laptop with an assumed role is enough.
Diagrams to keep open while you work: [1 who calls what](../diagrams/lab-02-1-who-calls-what.png), [2 how IAM decides](../diagrams/lab-02-2-iam-decision.png), [3 the tag is the door](../diagrams/lab-02-3-tag-door.png), [4 the four ARNs](../diagrams/lab-02-4-four-arns.png), [5 role A combined](../diagrams/lab-02-5-role-a-combined.png).
Status: run end to end on 2026-11-29 with AWS CLI 2.36 in `us-east-1`. The results below are real observations. Resources were kept until the user asked for cleanup.

## Part A: create identities
```bash
export REGION=us-east-1
aws bedrock-agentcore-control create-workload-identity --name lab-agent-a --region $REGION
aws bedrock-agentcore-control list-workload-identities --region $REGION
```
Record the `workloadIdentityArn`.

Tags on create. The CLI reference lists a tags option. Check the exact syntax first:
```bash
aws bedrock-agentcore-control create-workload-identity help | grep -i -A3 tags
```
Then create `lab-agent-b` with `Team=blue` and re-create or tag `lab-agent-a` with `Team=red` (use `tag-resource` if it exists: `aws bedrock-agentcore-control tag-resource help`).

Verify tags: `aws bedrock-agentcore-control list-tags-for-resource --resource-arn <arn>` (verify the command name with `help`).

Observed CLI (all confirmed with `help`):
```bash
aws bedrock-agentcore-control create-workload-identity --name lab-agent-a --tags Project=agentcore-study,Team=red
aws bedrock-agentcore-control list-tags-for-resource --resource-arn <arn>      # prints {"tags": {...}}
aws bedrock-agentcore-control tag-resource --resource-arn <arn> --tags Team=blue
aws bedrock-agentcore-control get-workload-identity --name lab-agent-a
```
Tags on create work. Both identities showed the expected tags.

## Part B: workload access token
Two IAM roles with a trust policy for your own principal (or use two sets of credentials):
- `LabAgentRoleA`: allow `bedrock-agentcore:GetWorkloadAccessToken` on the directory and `lab-agent-a` ARNs only.
- `LabAgentRoleB`: the same for `lab-agent-b`.

Directory and identity ARNs:
```
arn:aws:bedrock-agentcore:REGION:ACCOUNT:workload-identity-directory/default
arn:aws:bedrock-agentcore:REGION:ACCOUNT:workload-identity-directory/default/workload-identity/lab-agent-a
```
Fetch a token (CLI name to confirm: `aws bedrock-agentcore get-workload-access-token help`):
```bash
aws bedrock-agentcore get-workload-access-token --workload-name lab-agent-a --region $REGION
```
Or Python:
```python
from bedrock_agentcore.services.identity import IdentityClient
c = IdentityClient("us-east-1")
print(bool(c.get_workload_access_token(workload_name="lab-agent-a")))   # do not print the token
```
Do not print or store the token.

Observed: the CLI commands are `aws bedrock-agentcore get-workload-access-token --workload-name NAME` and `aws bedrock-agentcore get-workload-access-token-for-user-id --workload-name NAME --user-id ID`. The only output key is `workloadAccessToken` (1551 characters without a user, 1758 with a user ID). To act as a role without printing credentials, use `aws sts assume-role` inside a helper script and pass the three values only as environment variables of the child command.

## Part C: tests

| Test | Expected | Observed (error text) |
|------|----------|-----------------------|
| Role A fetches token for `lab-agent-a` | success | Success. Token of 1551 characters, not printed |
| Role A fetches token for `lab-agent-b` | AccessDenied | `AccessDeniedException`: `User: arn:aws:sts::<account>:assumed-role/LabAgentRoleA/... is not authorized to perform: bedrock-agentcore:GetWorkloadAccessToken on resource: .../workload-identity/lab-agent-b because no identity-based policy allows the bedrock-agentcore:GetWorkloadAccessToken action` |
| Role A with `GetWorkloadAccessTokenForUserId` (user_id="u1") but only `GetWorkloadAccessToken` allowed | AccessDenied | `AccessDeniedException`: not authorized to perform `bedrock-agentcore:GetWorkloadAccessTokenForUserId` on `.../workload-identity/lab-agent-a`, no identity-based policy allows it |
| Add the ForUserId action to Role A, call again | success | Success. Token of 1758 characters. The user ID `u1` is accepted without any check |
| Add explicit Deny for `GetWorkloadAccessTokenForUserId` on `*`, call again | AccessDenied despite Allow | `AccessDeniedException` on `GetWorkloadAccessTokenForUserId` although the Allow was still attached. The plain `GetWorkloadAccessToken` still succeeded (1551 characters). I did not capture the end of this message. The TagResource Deny later said "with an explicit deny" |
| Call it against a **Runtime-managed** identity (from Lab 1, if you kept it) | "WorkloadIdentity is linked to a service..." | `ValidationException`: `WorkloadIdentity is linked to a service and cannot retrieve an access token by the caller.` Observed on 2026-11-28 against the Lab 1 runtime's own identity, which Runtime named after the runtime ID |

## Part D: tag-based restriction
Goal: one role can use only workload identities whose `Team` tag equals its own principal tag.
1. Tag `LabAgentRoleA` with `Team=red`, and `LabAgentRoleB` with `Team=blue` (`aws iam tag-role`).
2. Replace the per-ARN allow with a wildcard on identities plus a condition (pattern from note 02):
   ```json
   {
     "Effect": "Allow",
     "Action": ["bedrock-agentcore:GetWorkloadAccessToken"],
     "Resource": [
       "arn:aws:bedrock-agentcore:REGION:ACCOUNT:workload-identity-directory/default",
       "arn:aws:bedrock-agentcore:REGION:ACCOUNT:workload-identity-directory/default/workload-identity/*"
     ],
     "Condition": { "StringEquals": { "aws:ResourceTag/Team": "${aws:PrincipalTag/Team}" } }
   }
   ```
3. Test both roles against both identities. Record results.

Questions to answer from the observed behavior. Do not assume:
- Did the condition apply to the directory ARN too? If the call failed, which resource caused it?
- Does the action support `aws:ResourceTag`? Check the [Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonbedrockagentcore.html). If it does not, use a different gate (Resource ARN naming, a permissions boundary, or tags on the principal only).
- Can the role change the tag? Add a Deny for `bedrock-agentcore:TagResource`/`UntagResource` and test.

### Observed in Part D (2026-11-29)
**1. My first policy failed for all four combinations.** One statement with the directory ARN and `identity/*` plus the `aws:ResourceTag/Team = ${aws:PrincipalTag/Team}` condition denied everyone. Even role A to `lab-agent-a` failed, and the error named the **directory** ARN (`.../workload-identity-directory/default`). The call is authorized against both resources, and the directory has no `Team` tag, so the condition can never match there.

**2. Fix: two statements.** The directory gets an unconditional Allow. `identity/*` gets the Allow with the tag condition:
```json
{"Version":"2012-10-17","Statement":[
 {"Sid":"Directory","Effect":"Allow","Action":"bedrock-agentcore:GetWorkloadAccessToken",
  "Resource":"arn:aws:bedrock-agentcore:REGION:ACCOUNT:workload-identity-directory/default"},
 {"Sid":"IdentitiesByTag","Effect":"Allow","Action":"bedrock-agentcore:GetWorkloadAccessToken",
  "Resource":"arn:aws:bedrock-agentcore:REGION:ACCOUNT:workload-identity-directory/default/workload-identity/*",
  "Condition":{"StringEquals":{"aws:ResourceTag/Team":"${aws:PrincipalTag/Team}"}}}]}
```
| Caller | Target | Result |
|--------|--------|--------|
| Role A (red) | `lab-agent-a` (red) | success |
| Role A (red) | `lab-agent-b` (blue) | AccessDenied |
| Role B (blue) | `lab-agent-a` (red) | AccessDenied |
| Role B (blue) | `lab-agent-b` (blue) | success |

So **`aws:ResourceTag` is supported for `GetWorkloadAccessToken` on workload identities.** The roles carry the `Team` tag as an IAM role tag (`aws:PrincipalTag/Team`).

**3. Control test: the tag alone decides.** An admin retagged `lab-agent-b` to `Team=red`. Role A then got a token for it. After restoring `Team=blue`, role A was denied again.

**4. Tagging is a second door.** `TagResource` is also authorized against both the directory ARN and the identity ARN.
- Role A with no tagging permission: `AccessDeniedException`, not authorized to perform `bedrock-agentcore:TagResource` on the directory.
- First attempt with an Allow on `identity/*` only: still denied, on the directory. The Allow needs the directory ARN too.
- With an Allow on the directory and `identity/*`: role A retagged `lab-agent-b` to `Team=red` and then fetched a token for it. A role that can tag can open the door itself.
- With an explicit Deny on `TagResource` and `UntagResource` on `*` added, the same call failed with "... with an explicit deny" and the tag stayed `blue`.

Exam point: restrict `TagResource` and `UntagResource` (and watch `aws:TagKeys`), or the tag condition is only as strong as the weakest role that can retag.

## Part E (optional): credential provider scoping
Create an API key credential provider (`aws bedrock-agentcore-control create-api-key-credential-provider help`). Write the four-resource policy from note 02 for `lab-agent-a`, and a Deny for another provider.

### Observed in Part E (2026-11-29)
Setup: two API key providers with fake keys, `lab-apikey-a` and `lab-apikey-b` (`create-api-key-credential-provider --name NAME --api-key VALUE --tags Project=agentcore-study`). The provider ARN is `.../token-vault/default/apikeycredentialprovider/NAME`. Each provider is backed by a Secrets Manager secret in your account, named `bedrock-agentcore-identity!default/apikey/NAME-<suffix>`. The data plane call is `aws bedrock-agentcore get-resource-api-key --workload-identity-token <token> --resource-credential-provider-name NAME`. The token comes from role A's own `get-workload-access-token` for `lab-agent-a`.

| Role A's `GetResourceApiKey` policy lists | Result: the error names this resource |
|---|---|
| nothing | the **provider** ARN |
| provider | the **identity** ARN |
| provider, identity | the **directory** ARN |
| provider, identity, directory | the **token vault** ARN |
| all four | `secretsmanager:GetSecretValue` on the provider's **secret** |
| all four plus `secretsmanager:GetSecretValue` on that secret | success. `apiKey` returned (28 characters, not printed) |

So the four-resource rule from note 02 is real, and each missing ARN is reported in this order. In my account a **fifth** requirement showed up: the caller's role also needed `secretsmanager:GetSecretValue` on the provider's secret. The scoping page I read lists only the four ARNs, so treat the fifth as an observation to verify in docs. I did not test whether a customer-managed secret or KMS key changes it.

Scoping and Deny:
- Role A asks for provider B while the policy names only provider A: `AccessDeniedException` on the provider B ARN, no identity-based policy allows it.
- Provider B allowed and an explicit Deny on provider B added: denied "with an explicit deny". Provider A kept working in the same policy.

Diagram: [4 the four ARNs](../diagrams/lab-02-4-four-arns.png).

## Moving parts at a glance
```
 SETUP  (admin = your IAM user)                 RUN TIME  (the agent)
 ------------------------------                 ----------------------------------
 aws bedrock-agentcore-control                  aws sts assume-role   (lab only)
   create-workload-identity --tags                       |
   tag-resource                                          v
   create-api-key-credential-provider           LabAgentRoleA  (tag Team=red)
            |                                            | signs the calls
            v                                            v
 +---------------------------------+  IAM checks  +-----------------------------+
 | workload-identity-directory     |<-------------| bedrock-agentcore (data)    |
 |   lab-agent-a   Team=red        | every ARN    |   get-workload-access-token |
 |   lab-agent-b   Team=blue       |              |   get-resource-api-key      |
 +---------------------------------+              +--------------+--------------+
 +---------------------------------+                             |
 | token-vault/default             |<----------------------------+
 |   lab-apikey-a    lab-apikey-b  |   returns the key, or AccessDenied
 +----------------+----------------+
                  | each provider is backed by
                  v
 Secrets Manager secret   (role also needs secretsmanager:GetSecretValue)
```

| Moving part | Name in the lab | Who creates it | Who or what checks it | What to remember |
|---|---|---|---|---|
| Admin | IAM user `devKiquetal` | you | IAM | Does setup. The agent role must not have these permissions |
| Agent role | `LabAgentRoleA` (red), `LabAgentRoleB` (blue) | admin | IAM policy evaluation | One role per agent. The role tag is `aws:PrincipalTag/Team` |
| Workload identity | `lab-agent-a` (red), `lab-agent-b` (blue) | admin, `create-workload-identity --tags` | IAM, with `aws:ResourceTag/Team` | You create it for a self-hosted agent |
| Directory | `workload-identity-directory/default` | exists already | IAM, as a resource of every call | Has no tags. It needs its own unconditional Allow |
| Token vault | `token-vault/default` | exists already | IAM, one of the four ARNs | Holds the providers |
| Credential provider | `lab-apikey-a`, `lab-apikey-b` | admin | IAM, one of the four ARNs | Not bound to an identity. Only the role's policy decides |
| Secret | one Secrets Manager secret per provider | the service | `secretsmanager:GetSecretValue` | A fifth requirement I observed (verify in docs) |
| Control plane API | `bedrock-agentcore-control` | n/a | IAM | Setup calls: create, tag, list |
| Data plane API | `bedrock-agentcore` | n/a | IAM | Run time calls: token and API key |
| Helper script | `lab-workdir/as_role.sh` | me | n/a | Lab only. Assumes a role for one command and never prints the credentials |

Counts to remember: a token call checks **2 ARNs** (directory, identity, with the tag match on the identity). An API key call checks **4 ARNs** (provider, identity, directory, vault) **plus** the secret read. An explicit Deny beats any Allow.

## Cleanup checklist
- [x] Delete the inline policies on both roles first (`list-role-policies`), then the roles `LabAgentRoleA` and `LabAgentRoleB`
- [x] `aws bedrock-agentcore-control delete-workload-identity --name lab-agent-a` and `lab-agent-b`
- [x] Delete both API key providers (`aws bedrock-agentcore-control delete-api-key-credential-provider --name lab-apikey-a`, same for `lab-apikey-b`; check `help` for the exact name). This should also remove their Secrets Manager secrets: verify with `aws secretsmanager list-secrets`
- [x] Delete `LabAgentRoleA` and `LabAgentRoleB` and their policies
- [x] `list-workload-identities` shows none of the lab names

All items run and verified with list calls on 2026-12-04. Resources that predate the labs were left in place.
