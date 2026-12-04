# Blog notes: AWS Securing Agent Identities Demonstrated

Raw material for a blog post. Everything below comes from the labs in this repo (run in a test account, 2026-11-28 to 2026-12-04). Nothing here describes the exam tasks.

## Before you publish
- **Do not publish exam tasks or wording.** Certification programs normally forbid it. Write about the skills and your own labs. Check the rules on the AWS Skill Builder assessment page and the Credly/AWS candidate agreement.
- No real account IDs, ARNs with account IDs, tokens, passwords, client secrets or Cognito pool and client IDs. Use `ACCOUNT` and `<pool id>`.
- The exam format (hands-on, 135 minutes, three objectives) was taken from AWS announcements and third-party summaries. Check the assessment page before you state it as fact.
- State that this is unofficial and not affiliated with AWS (the README already does).
- Sharing the Credly badge link is your choice. It is not in the repo.

## Suggested title ideas
- "What I learned securing AI agent identities on Amazon Bedrock AgentCore"
- "Seven IAM and JWT surprises in AgentCore Identity"

## Outline
1. **Why agent identity is different.** An agent is neither a human nor a machine. Four questions cover it: who is the agent, who may call it, what may it call, who did what. (`notes/00-mental-model.md`)
2. **The three zones.** Inbound (who may call), identity (who is the agent, what token), outbound (what may it get). One diagram: `diagrams/mental-model-one-page.png`.
3. **How I studied.** Read, build, break on purpose, fix. Real error text beat documentation.
4. **Findings that surprised me** (table below).
5. **Runtime-hosted vs self-hosted.** What Runtime protects automatically and what you still create: `diagrams/runtime-vs-you-protections.png`.
6. **Detection.** What CloudTrail and CloudWatch really show (see table).
7. **Tips for others.** Practice with timed faults, read errors for the resource name, write policies from memory.

## Findings worth a paragraph each (all observed, test account)
| # | Finding | Where |
|---|---|---|
| 1 | A Cognito **access token has `client_id` and no `aud`**, so `allowedAudience` can never match it. Use `allowedClients`. | Lab 1 |
| 2 | Auth errors are not all 401: missing token, bad signature and claim mismatches are 401 `UnrecognizedClientException`. A token that cannot be parsed, or an empty `Bearer `, is 403. | Lab 1 |
| 3 | `GetWorkloadAccessToken` is authorized against **two ARNs**: the directory and the identity. A tag condition on a combined statement denies everyone, because the directory has no tags. Split into two statements. | Lab 2 |
| 4 | **The tag is the door.** A role that may `TagResource` can retag an identity and let itself in. An explicit Deny on `TagResource` and `UntagResource` closes it. | Lab 2 |
| 5 | Runtime-managed identities cannot fetch tokens directly ("linked to a service"). Identities you create can. | Lab 1 and 2 |
| 6 | `GetResourceApiKey` reports missing ARNs in order: provider, identity, directory, vault. With all four allowed, my call then needed `secretsmanager:GetSecretValue` on the provider's secret (not on the docs page I read). | Lab 2 part E |
| 7 | `InvokeAgentRuntime` is authorized against the runtime ARN and `runtime-endpoint/DEFAULT`. A resource policy statement allows exactly **one** resource ARN. | Lab 3 |
| 8 | A custom claim on `cognito:groups` works, but a **new token** is needed after joining the group. | Lab 3 |
| 9 | A bearer token to a SigV4 runtime, or a SigV4 call to a JWT runtime, gets `403 Authorization method mismatch`. IAM is checked first. | Lab 3 |
| 10 | Switching a runtime's authorizer type in place works, but an attached resource policy blocks it, and the `Authorization` header allowlist is JWT-only. | Lab 3 |
| 11 | In CloudTrail event history, identity data-plane calls (`GetWorkloadAccessToken*`, `GetResourceApiKey`) appear as management events with `errorCode`. `InvokeAgentRuntime` did not appear. EventBridge received identity create/delete but not the token calls within 11 minutes. | Lab 4 |
| 12 | IAM-denied token calls still increment `WorkloadAccessTokenFetchFailures` (`ExceptionType=AccessDeniedException`), so one alarm covers them. | Lab 4 |

## Diagrams that work well in a post
- `diagrams/mental-model-one-page.png`
- `diagrams/runtime-vs-you-protections.png`
- `diagrams/lab-02-3-tag-door.png`
- `diagrams/lab-02-4-four-arns.png`
- `diagrams/real-world-token-flow.png`

## Honest limits to mention
- Lab 5 (the timed dry run) was not done. The real exam was the first timed attempt.
- Some behaviors are marked "verify in docs": the secret-read requirement, which JWT type `GetWorkloadAccessTokenForJWT` accepts, runtime versions and endpoints (not tested in the labs).
- The labs ran in one account and one region (`us-east-1`) on CLI versions of that week. AWS changes this service often.

## Sources
- AWS docs pages listed in `notes/06-references.md`.
- The re:Invent 2025 SEC313 session on AgentCore Identity (recording and a third-party transcript summary).
