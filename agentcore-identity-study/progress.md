# Progress tracker

The lab coach agent reads this file at the start of every session and updates it at the end. You can edit it by hand too. The README progress table is the short summary. This file holds the detail.

Rules for entries: no tokens, secrets or real account IDs (use `111122223333`). Dates are `YYYY-MM-DD`.

## Next action
**All lab resources are deleted and verified (2026-12-04). The exam has been taken and the user reports the badge. Remaining work: the blog post (see `blog-notes.md`). Optional leftovers: notes 00 and 04, `courses/01` to `courses/05`, Lab 5 dry run (skipped), and the CloudWatch Transaction Search setting that the Lab 1 CLI enabled.** (Agent: replace this line at the end of every session.)

## Blocks
| Block | Content | Status | Started | Finished | Time spent |
|-------|---------|--------|---------|----------|------------|
| 1 | Notes 00, 01, 03. SimuLearn replacement 01. Lab 1 | done (note 00 and `courses/01` not done) | 2026-11-28 | 2026-11-28 | |
| 2 | Note 02. SimuLearn replacement 02. Lab 2 | done (`courses/02` not done) | 2026-11-29 | 2026-12-04 | |
| 3 | Lab 3 | done (parts A to E run, resources kept) | 2026-12-01 | 2026-12-03 | |
| 4 | Note 04. Lab 4 | done (alarms 1 and 3 fired, 2 and 4 not built) | 2026-12-02 | 2026-12-04 | |
| 5 | Lab 5 dry run (135 min) | skipped (not run before the exam) | | | |
| 6 | Cheat sheet review, exam | exam taken, badge reported by the user (2026-12-04). Cheatsheet sections 1 to 4 not filled in | | 2026-12-04 | |

Status values: `not started`, `in progress`, `done`, `needs redo`.

## Reading
| Note | Read | Date | Questions left |
|------|:----:|------|----------------|
| 00 mental model | [ ] | | |
| 01 AgentCore Identity | [x] | 2026-11-29 | |
| 02 IAM refresher | [x] | 2026-11-29 | |
| 03 JWT, OIDC, Cognito | [x] | 2026-11-29 | |
| 04 detection | [ ] | | |
| 05 troubleshooting table | [x] | 2026-11-29 | |
| 07 component map | [x] | 2026-11-29 | |

## Lab steps
Tick a step only after you ran it and saw the result.

### Lab 1: Cognito + JWT authorizer
- [x] Prerequisites checked (AWS CLI, `jq`, `uv`, `agentcore --version`)
- [x] Cognito pool, client, user created
- [x] Token decoded, claims table filled
- [x] JWT runtime deployed
- [x] Happy-path invoke returned 200
- [x] Test A no token, B tampered, C wrong client, D wrong audience, E wrong scope recorded
- [x] Config fixed back, 200 confirmed
- [x] Cleanup done and verified (the CloudWatch Transaction Search setting was not reverted)

### Lab 2: self-hosted identity and tags
- [x] Two workload identities created and tagged
- [x] Token fetch tests recorded
- [x] Tag condition tested, `aws:ResourceTag` support confirmed or refuted
- [x] Cleanup done and verified (2026-12-04)

### Lab 3: SigV4 vs JWT
- [x] SigV4 runtime and scoped caller policy
- [x] Resource-based policy tested
- [x] Scoped JWT (scope and custom claim) tested
- [x] One authorizer type per runtime confirmed
- [x] Cleanup done and verified (2026-12-04)

### Lab 4: detection
- [ ] Observability enabled on identity resources
- [x] CloudTrail discovery table filled in note 04
- [ ] Four alarms built and each one fired (2 of 4 done and fired: token fetch failures and identity changes. The user-ID and denied-call alerts need a trail to CloudWatch Logs)
- [x] Cleanup done and verified (2026-12-04)

### Lab 5: timed dry run
- [ ] Setup with seeded faults
- [ ] Tasks 1 to 7 timed (record total minutes below)
- [ ] Debrief written

## Dry run results
| Attempt | Date | Total minutes | Tasks passed (of 7) | Slowest task |
|---------|------|---------------|---------------------|--------------|
| 1 | | | | |
| 2 | | | | |

## Open questions (resolve in labs, then update the notes)
| # | Question | Where to answer | Answer | Notes updated |
|---|----------|-----------------|--------|---------------|
| 1 | Does a Cognito access token pass when `allowedAudience` is set? | Lab 1 test D | No. 401 "Claim 'aud' value mismatch with configuration." | [x] |
| 2 | Exact status and body for each failed invoke (401 vs 403) | Lab 1, Lab 3 | JWT runtime done (Lab 1 table): 401 for missing token, bad signature, client, aud, scope. 403 for an unparseable token and an empty `Bearer `. SigV4 runtime still open (Lab 3) | [ ] |
| 3 | Which AgentCore actions support `aws:ResourceTag`? | Lab 2, course 02 | `GetWorkloadAccessToken` on workload identities: yes. The directory ARN is authorized too and has no tag, so it needs its own unconditional statement. `TagResource` also checks both ARNs. Other actions not tested | [x] |
| 4 | Which Identity calls appear in CloudTrail, and as which event type? | Lab 4 | In event history as management events: Create/Delete/TagResource, GetWorkloadAccessToken (plain, ForUserId, ForJWT), GetResourceApiKey, PutResourcePolicy, with `errorCode` on denials. `InvokeAgentRuntime`: zero events (not a management event). Data-plane Identity calls did not reach EventBridge in 11 minutes | [x] |
| 5 | Can a runtime switch between SigV4 and JWT in place? | Lab 3 part E | Yes, both directions, same ARN. Two blockers: an attached resource policy, and an `Authorization` header allowlist when moving to IAM | [x] |
| 6 | Exact CLI names for tagging workload identities and fetching a workload token | Lab 2 | `create-workload-identity --tags K=V,K=V`, `tag-resource --resource-arn --tags`, `list-tags-for-resource --resource-arn`, `aws bedrock-agentcore get-workload-access-token --workload-name` | [x] |
| 7 | Why does the caller role also need `secretsmanager:GetSecretValue` for an API key provider, and does it depend on a managed vs referenced secret? | Lab 2 part E, docs | Observed: with all four ARNs allowed the call failed on `secretsmanager:GetSecretValue` for the provider's secret and worked once granted. Reason not confirmed | [ ] |

## Session log
Newest first. One entry per session.

### Template
```
### YYYY-MM-DD HH:MM to HH:MM, Block N
- Did:
- Observed (real errors and status codes):
- Fixed in notes or labs:
- Cleanup verified: yes/no (what is left):
- Next action:
```

### 2026-12-04 09:50 to 12:30, closing
- Did: reading and answer sheets for practice challenges (no AWS queries during these, by the user's choice), then the exam. The user reports the badge. Ran the full cleanup afterwards with profile `devKiquetal` in `us-east-1`.
- Cleanup verified: yes, by list calls. Deleted: runtimes `SigV4Agent` and `OAuthAgent` with their stack and execution role, the Cognito pool `lab-user-pool`, roles `LabAgentRoleA`, `LabAgentRoleB`, `LabCallerRole`, `LabCallerNone`, identities `lab-agent-a` and `lab-agent-b`, API key providers `lab-apikey-a` and `lab-apikey-b` (secrets gone), two alarms, the metric filter, the log group, the EventBridge rule and the log resource policy. Left in place on purpose: the older `CDKToolkit` stack, the other 5 Cognito pools, the `Lab2Redshift` and `Lab2Stack` roles and the trail `management-events` (none are from this study). Not reverted: the CloudWatch Transaction Search setting that the Lab 1 CLI enabled.
- Next action: write the blog post from `blog-notes.md`.

### 2026-12-03 13:33 to 14:10, Block 3
- Did: Lab 3 parts D and E with profile `devKiquetal` in `us-east-1`. Created a new lab pool, a group `agents`, a JWT runtime `OAuthAgent` with a custom claim rule, and tested tokens before and after group membership. Ran the cross-checks (bearer to SigV4, SigV4 to JWT). Switched runtimes between authorizer types in place.
- Observed (real errors and status codes): token without the group claim 401 `Authorization denied`. The old token stays denied after joining the group. A new token with `cognito:groups` 200. Cross-method calls 403 `Authorization method mismatch`. A resource policy blocks changing `authorizerConfiguration`. The `Authorization` header allowlist works only with a JWT authorizer.
- Fixed in notes or labs: Lab 3 tables, parts D and E.
- Cleanup verified: not done. Running: runtimes `SigV4Agent` (now JWT) and `OAuthAgent` (now IAM), a Cognito pool `lab-user-pool`, roles `LabCallerRole` and `LabCallerNone`, Lab 2 resources, and the Lab 4 alarms, rule, log group and log resource policy.
- Next action: Lab 5 dry run, then cleanup of everything.

### 2026-12-02 17:10 to 17:35, Block 4
- Did: Lab 4 discovery and two alarms with profile `devKiquetal` in `us-east-1`. Looked up CloudTrail events and metrics. Built `lab-token-fetch-denied` (CloudWatch alarm on the failure metric) and `lab-identity-changes` (EventBridge rule, log group, metric filter, alarm). Both fired.
- Observed (real errors and status codes): see note 04 discovery table. Key points: data-plane Identity calls appear in event history as management events with `errorCode`; `InvokeAgentRuntime` does not appear; EventBridge received identity create and delete but not the token calls.
- Fixed in notes or labs: note 04 discovery table and the metric list, Lab 4 results.
- Cleanup verified: not done. Running: 2 alarms, 1 metric filter, log group `/lab/agentcore-events`, EventBridge rule `lab-agentcore-api-calls`, log resource policy `lab-events-to-logs`, plus the Lab 2 and Lab 3 resources.
- Next action: decide on a trail to CloudWatch Logs for alarms 2 and 4, then the Lab 3 parts D and E.

### 2026-12-01 17:00 to 17:40, Block 3
- Did: started Lab 3 with profile `devKiquetal` in `us-east-1`. Deployed `SigV4Agent` (`AWS_IAM` authorizer) in the Lab 1 project. Parts A, B and C run. Parts D and E not run. Rows that need a JWT runtime (X-to-Y runtime, bearer to SigV4, SigV4 to JWT) not run.
- Observed (real errors and status codes): invoke is authorized against the runtime ARN and `runtime-endpoint/DEFAULT`. The user-ID header needs `InvokeAgentRuntimeForUser`, and an explicit Deny blocks it while normal invoke works. A resource policy statement allows exactly one resource ARN. A Deny there blocks the admin too.
- Fixed in notes or labs: Lab 3 tables and Part C results. The boto3 snippet in Part A needs the CLI instead (the local boto3 had no `bedrock-agentcore`).
- Cleanup verified: not done. Running: runtime `SigV4Agent` with a resource policy, roles `LabCallerRole` and `LabCallerNone`, plus the Lab 2 resources.
- Next action: Lab 3 parts D and E, then Lab 4.

### 2026-11-29 11:44 to 12:06, Block 2
- Did: ran Lab 2 end to end with profile `devKiquetal` in `us-east-1`. Created workload identities `lab-agent-a` (Team=red) and `lab-agent-b` (Team=blue), roles `LabAgentRoleA` and `LabAgentRoleB`, and tested token fetches, the user-ID path, an explicit Deny, the tag condition and tagging permissions.
- Observed (real errors and status codes): per-ARN policy: A to agent-a works, A to agent-b AccessDenied. `ForUserId` needs its own Allow, and an explicit Deny beats the Allow. First tag policy (one statement with the directory) denied everyone because the directory ARN has no tag. Two statements fix it. `TagResource` also needs the directory ARN. A role that may tag can retag and open the door, and an explicit Deny blocks it ("with an explicit deny"). The "linked to a service" error was reproduced against the Lab 1 runtime identity on 2026-11-28.
- Fixed in notes or labs: Lab 2 tables and Part D results, note 02 tag pattern, cheatsheet commands and errors, open questions 3 and 6.
- Part E added the same day: two API key providers (`lab-apikey-a`, `lab-apikey-b`). Four-resource rule confirmed (errors name provider, identity, directory, vault in turn). A fifth requirement appeared: `secretsmanager:GetSecretValue` on the provider's secret (verify in docs). Explicit Deny on a provider works. Diagram 4 added.
- Cleanup verified: not done on purpose. Resources are kept until the user says delete: 2 workload identities, 2 IAM roles with inline policies, 2 API key providers (each with a Secrets Manager secret).
- Next action: read note 02 and the Lab 2 results, then say when to run the Lab 2 cleanup.

### 2026-11-28 18:37 to 19:37, Block 1
- Did: studied how Cognito, Runtime, Strands, Bedrock and Identity fit together (3 diagrams in `diagrams/`). Watched the re:Invent SEC313 session to about minute 49. Ran Lab 1 end to end with profile `devKiquetal` in `us-east-1`, an account that already had 5 Cognito pools and a 2022 `CDKToolkit` stack (neither touched).
- Observed (real errors and status codes): happy path 200. No token 401 `MissingAuthenticationTokenException`. Payload tampered 403 "Failed to parse token". Signature tampered 401 "Invalid Signature for bearerToken". Wrong client 401 "Claim 'client_id' value mismatch". Wrong audience 401 "Claim 'aud' value mismatch". Wrong scope 401 "Authorization denied". Real scope 200. Empty `Bearer ` 403 with a SigV4-style message.
- Fixed in notes or labs: Lab 1 commands updated for CLI 1.3.0 (`--skip-git`, `--tags`, `--skip-bootstrap`, `remove all --yes`, no `uv init`). Results tables, cheatsheet section 6, notes 03 and 05, and the references filled from real results.
- Cleanup verified: yes. Runtime, stack (`DELETE_COMPLETE`), IAM role and the lab Cognito pool are gone. Left behind: the CloudWatch Transaction Search setting the CLI enabled, and `lab-workdir/` token files (git-ignored).
- Next action: finish the reading and `courses/01`, then Block 2.

