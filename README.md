# AWS Securing Agent Identities Demonstrated: study kit

Notes, hands-on labs, a study plan and a cheat sheet for the free AWS Skill Builder microcredential **AWS Securing Agent Identities Demonstrated**. The kit uses only free material: AWS docs, AWS sample repos and your own AWS account. It does not need paid SimuLearn courses.

## About the exam
Details come from third-party summaries and AWS announcements. Confirm them on the AWS Skill Builder assessment page before booking.

- Hands-on lab, 135 minutes, in an AWS-provisioned environment. No hints, no multiple choice. Free.
- Objectives:
  1. Restrict workload identity access with tags, and provision identities for self-hosted agents.
  2. Configure scoped JWT authorization and a SigV4 authentication path.
  3. Detect identity security events with CloudTrail and CloudWatch.
- Credly badge, valid 12 months. A failed attempt means a 25-day wait.

## Where to start
Open [agentcore-identity-study/plans.md](agentcore-identity-study/plans.md). It has the reading order, a 2-hour first block, the later blocks and a progress checklist.

`plans.md` also maps the recommended courses (SimuLearn, Cloud Quest, "Building Production-Ready AI Agents with Amazon Bedrock AgentCore") to blocks and says which have a free replacement. SimuLearn is not used: [courses/01](courses/01-replaces-simulearn-agentcore-runtime/README.md) and [courses/02](courses/02-replaces-simulearn-iam/README.md) replace it with free docs and tutorials. Take your notes for each course in its own folder under [courses/](courses/README.md).

The method is read, build, break on purpose, then fix. The exam is a fix-it lab, so reading alone will not be enough.

## Progress
This README is the main status file. Update it whenever a block, lab or note changes. Detailed tracking is in [agentcore-identity-study/progress.md](agentcore-identity-study/progress.md). Last updated: 2026-12-04.

| Block | Content | Status |
|-------|---------|--------|
| 1 | Notes 00, 01, 03 and Lab 1 | in progress (Lab 1 done and cleaned up) |
| 2 | Note 02 and Lab 2 (self-hosted identity, tags) | done (resources cleaned up) |
| 3 | Lab 3 (SigV4 vs JWT) | done (parts A to E run, cleaned up) |
| 4 | Note 04 and Lab 4 (detection) | done (alarms 1 and 3 fired, 2 and 4 not built, cleaned up) |
| 5 | Lab 5 (timed dry run) | skipped |
| 6 | Cheat sheet review and exam | exam taken, badge reported by the user |

## Contents
| Path | What it is |
|------|------------|
| [plans.md](agentcore-identity-study/plans.md) | Study plan, schedule, checklist |
| [progress.md](agentcore-identity-study/progress.md) | Detailed tracker the lab coach agent reads and updates: next action, lab steps, open questions, session log |
| [blog-notes.md](agentcore-identity-study/blog-notes.md) | Outline and verified findings for a blog post, with a list of what not to publish |
| [cheatsheet.md](agentcore-identity-study/cheatsheet.md) | One-page sheet you fill in as you study |
| [notes/00-mental-model.md](agentcore-identity-study/notes/00-mental-model.md) | The four questions: who is the agent, who may call it, what may it call, who did what |
| [notes/01-agentcore-identity.md](agentcore-identity-study/notes/01-agentcore-identity.md) | Workload identities, workload access tokens, inbound and outbound auth |
| [notes/02-iam-refresher.md](agentcore-identity-study/notes/02-iam-refresher.md) | AgentCore-specific IAM, tag-based access, resource policies |
| [notes/03-jwt-oidc-cognito.md](agentcore-identity-study/notes/03-jwt-oidc-cognito.md) | JWT claims, OIDC discovery, Cognito, common 401 causes |
| [notes/04-detection-cloudtrail-cloudwatch.md](agentcore-identity-study/notes/04-detection-cloudtrail-cloudwatch.md) | Metrics, spans, CloudTrail, alarm patterns |
| [notes/05-troubleshooting-table.md](agentcore-identity-study/notes/05-troubleshooting-table.md) | Symptom, cause, fix |
| [notes/06-references.md](agentcore-identity-study/notes/06-references.md) | All links and video search terms |
| [notes/07-component-map-and-protections.md](agentcore-identity-study/notes/07-component-map-and-protections.md) | ASCII map of AgentCore components, who talks to whom, and how to protect each connection |
| [diagrams/lab-01-agentcore-components.png](agentcore-identity-study/diagrams/lab-01-agentcore-components.png) | Lab 1 diagram of the AgentCore parts only (Runtime JWT authorizer, workload identity, workload access token, detection), mapped to the three exam objectives. Editable source: `.drawio` in the same folder. Export PNG with `docker run --rm -v "$PWD":/data -w /data rlespinasse/drawio-export:v4.5.0 --format png --border 20 --scale 1.5 --remove-page-suffix --output . FILE.drawio` (run as root, not `--user`) |
| [diagrams/component-boundaries.png](agentcore-identity-study/diagrams/component-boundaries.png) | Who does what and the limit of each part: Cognito, Runtime, Strands, Bedrock, Identity, third-party API. Editable source: `component-boundaries.drawio` in the same folder. |
| [diagrams/identity-inbound-outbound-flow.png](agentcore-identity-study/diagrams/identity-inbound-outbound-flow.png) | Flow from the re:Invent SEC313 session: user and IdP, Identity inbound auth, bring-your-own agent runtime, outbound auth, AWS and external resources. Editable source: `identity-inbound-outbound-flow.drawio` in the same folder. |
| [diagrams/identity-four-components.png](agentcore-identity-study/diagrams/identity-four-components.png) | The four AgentCore Identity components (authorizer, workload identity directory, token vault, resource credential provider) and the boundary of each. Editable source: `identity-four-components.drawio` in the same folder. |
| [diagrams/identity-hosted-vs-self-hosted.png](agentcore-identity-study/diagrams/identity-hosted-vs-self-hosted.png) | Two lanes: Runtime-hosted (identity auto-created, token fetch blocked for your code) vs self-hosted (you create the identity, your IAM role fetches the token). Editable source: `identity-hosted-vs-self-hosted.drawio` in the same folder. |
| [diagrams/real-world-token-flow.png](agentcore-identity-study/diagrams/real-world-token-flow.png) | Real-world flow: one login returns ID, access and refresh tokens. Which token goes where, and where the fine-grained access comes from (scope, sub + iss, groups claim, third-party consent). Editable source: `real-world-token-flow.drawio` in the same folder. |
| [diagrams/lab-02-1-who-calls-what.png](agentcore-identity-study/diagrams/lab-02-1-who-calls-what.png) | Lab 2 diagram 1: setup side (admin, control plane) vs run time side (agent role, data plane), which API each step calls, and lab vs real world. Source: `lab-02-1-who-calls-what.drawio`. |
| [diagrams/lab-02-2-iam-decision.png](agentcore-identity-study/diagrams/lab-02-2-iam-decision.png) | Lab 2 diagram 2: how IAM decides one `GetWorkloadAccessToken` call (explicit Deny, directory, identity plus tag), the four combinations, and why my first policy failed. Source: `lab-02-2-iam-decision.drawio`. |
| [diagrams/lab-02-3-tag-door.png](agentcore-identity-study/diagrams/lab-02-3-tag-door.png) | Lab 2 diagram 3: the tag is the door. A role that can retag opens it itself, and an explicit Deny closes it. Source: `lab-02-3-tag-door.drawio`. |
| [diagrams/lab-02-4-four-arns.png](agentcore-identity-study/diagrams/lab-02-4-four-arns.png) | Lab 2 diagram 4 (Part E): the four ARNs of `GetResourceApiKey` in the order IAM reports them, the fifth requirement I observed (`secretsmanager:GetSecretValue`), and the Deny guardrail. Source: `lab-02-4-four-arns.drawio`. |
| [diagrams/lab-02-5-role-a-combined.png](agentcore-identity-study/diagrams/lab-02-5-role-a-combined.png) | Lab 2 diagram 5: LabAgentRoleA's five inline policies combined with each resource (directory, identities, providers, vault, secrets). Solid border = observed, dashed = derived from the policy. Source: `lab-02-5-role-a-combined.drawio`. |
| [diagrams/identity-where-the-call-happens.png](agentcore-identity-study/diagrams/identity-where-the-call-happens.png) | Where the calls happen: who authenticates the caller and who calls the workload token API, for Runtime-hosted vs self-hosted agents. Editable source: `identity-where-the-call-happens.drawio` in the same folder. |
| [diagrams/runtime-vs-you-protections.png](agentcore-identity-study/diagrams/runtime-vs-you-protections.png) | Eight layers, three columns: what Runtime protects automatically, what you still create or configure even on Runtime (with the code or config), and what you add when self-hosted. Editable source: `runtime-vs-you-protections.drawio` in the same folder. |
| [diagrams/agent-anatomy.png](agentcore-identity-study/diagrams/agent-anatomy.png) | Anatomy of one agent (code, IAM role, workload identity, tag), side by side for self-hosted and Runtime-hosted. Shows the trust policy and the permission policy as separate arrows, and the inbound authorizer. Editable source: `agent-anatomy.drawio` in the same folder. |
| [diagrams/mental-model-one-page.png](agentcore-identity-study/diagrams/mental-model-one-page.png) | One-page mental model: three questions (inbound, identity, outbound), what decides each, the classic failures, plus detection and who-calls-what. Source: `mental-model-one-page.drawio`. |
| [labs/lab-01-cognito-jwt-runtime.md](agentcore-identity-study/labs/lab-01-cognito-jwt-runtime.md) | Cognito, JWT authorizer, deploy, break and record errors |
| [labs/lab-02-self-hosted-identity-tags.md](agentcore-identity-study/labs/lab-02-self-hosted-identity-tags.md) | Self-hosted workload identity and tag-based access |
| [labs/lab-03-sigv4-vs-jwt.md](agentcore-identity-study/labs/lab-03-sigv4-vs-jwt.md) | SigV4 versus JWT, resource policy, scoped JWT |
| [labs/lab-04-detection.md](agentcore-identity-study/labs/lab-04-detection.md) | CloudTrail and CloudWatch detection |
| [labs/lab-05-timed-dry-run.md](agentcore-identity-study/labs/lab-05-timed-dry-run.md) | 135-minute timed dry run |
| [courses/](courses/README.md) | One notes template per recommended course (SimuLearn, Cloud Quest, Production-Ready Agents), with priority and status |

## Lab coach agent (Kiro)
The repo has a Kiro agent in [.kiro/agents/agentcore-lab-coach.json](.kiro/agents/agentcore-lab-coach.json). It runs the labs with you in your own AWS account, records the real errors in the lab tables, runs the cleanup checklists, and updates this README. It only exists in this repo, not in `~/.kiro/agents`.

### How to start testing
1. **Install the tools** (the AgentCore CLI is not installed by default):
   ```bash
   npm install -g @aws/agentcore      # needs Node.js 20.12 or later
   agentcore --version
   ```
   If that errors, an old pip package named `bedrock-agentcore-starter-toolkit` may be shadowing it. Run `pip uninstall bedrock-agentcore-starter-toolkit` and open a new terminal.
2. **Point the AWS CLI at a test account:** `aws sts get-caller-identity` and `aws configure get region`. Use `us-east-1` unless you have a reason not to.
3. **Start the agent from the repo root:**
   ```bash
   kiro-cli chat --agent agentcore-lab-coach
   ```
   Or inside a chat session, run `/agent swap agentcore-lab-coach`.
4. **Say:** `setup`. It checks your tools, profile and region.
5. **Then say:** `start lab 1`. Work one lab per session and let it run the cleanup at the end.

Rules the agent follows: it works inside `lab-workdir/` (git-ignored), tags resources with `Project=agentcore-study`, never writes tokens or real account IDs into files, and asks before deletes outside a cleanup checklist. This repo is public, so keep it that way.

Permissions: the agent is pre-approved to run shell commands (including `git`, `aws`, `agentcore`, `jq`, `python3`, `uv`, `npm`, `curl`, `gh`), AWS API calls, file writes inside this repo's folders, and web fetches, so it does not ask on every step. It is still blocked from force-push, `git reset --hard`, `rm -rf` on `/`, `~` or `..`, creating IAM users or access keys, `aws organizations`, and `gh repo delete`. Run it only in a test account. Change the lists in [.kiro/agents/agentcore-lab-coach.json](.kiro/agents/agentcore-lab-coach.json) to tighten or loosen this.

## Requirements
- An AWS account where you can create Cognito pools, IAM roles, AgentCore runtimes and workload identities. A Bedrock model enabled for the sample agent in Lab 1.
- AWS CLI (latest), `jq`, `python3`, `uv`, Node.js 20.12 or later, and the AgentCore CLI (`npm install -g @aws/agentcore`, see [Get started](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-get-started-cli.html)).
- Labs create billable resources. Each lab ends with a cleanup checklist. Run it at the end of every session.

## Accuracy
Facts were checked against the AWS developer guide on 2026-11-26. Anything not confirmed is marked "(verify in docs)" in the notes. Known open points:
- Which AgentCore Identity calls appear in CloudTrail. The docs say Runtime invoke and control plane calls are recorded, and list explicit CloudTrail pages only for Gateway and Agent Registry. Identity calls are unconfirmed. Lab 4 has you find out in your own account.
- Which AgentCore IAM actions support `aws:ResourceTag` conditions. Check the [Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonbedrockagentcore.html).
- Some lab commands are marked "check with `help`" because I could not confirm the exact CLI names. The service and CLI change often, so trust the current AWS docs over these notes.

## Security
Do not commit tokens, passwords or account IDs. The labs tell you not to print tokens.

## Status
Version `v0.1.0`: Labs 1 to 4 were run end to end against a live account (2026-11-28 to 2026-12-03) and their tables hold real observations. Lab 5 (the timed dry run) was not run. All lab resources were deleted afterwards. Blog material: [blog-notes.md](agentcore-identity-study/blog-notes.md).

This is an unofficial study aid and is not affiliated with AWS.
