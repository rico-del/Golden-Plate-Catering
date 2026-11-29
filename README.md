# Golden Plate Catering — Production Website + Serverless Migration

End-to-end design, build, deployment, and operation of a real client's public website — migrated from a classic EC2 stack to AWS serverless, with the live sites, infrastructure code, CI/CD, observability, and cost controls all owned by one engineer: me.

**Live production site (v1, EC2-backed):** [goldenplatecatering.duckdns.org](https://goldenplatecatering.duckdns.org/) — serving continuously since 27 October 2026.

**Live parallel deployment (v2, serverless):** https://dzt6bevv9qr68.cloudfront.net — fully deployed through the gated pipeline; public DNS has deliberately not been cut over while functionality and user acceptance are tested.

## Highlights

- **Two production architectures designed, built, and operated hands-on:** v1 runs on EC2 + MongoDB Atlas with an immutable release pipeline and rollback; v2 is a serverless stack (CloudFront + private S3, API Gateway HTTP API, Lambda, DynamoDB, Cognito, SNS) defined as an isolated Terraform stack.
- **Deployment safety as a first-class concern:** manual-gated Terraform workflow with plan artifact reuse, an automated plan policy that rejects any non-v2 or destructive change, environment-scoped OIDC roles (no long-lived keys), and pinned-by-digest Trivy scanning after the 2026 Trivy supply-chain incident.
- **Evidence-driven cost analysis:** the v1 host has run continuously since 27 October 2026; the serverless stack will be run for the **same window** so the cost comparison is measured from both architectures over an identical period, with Prometheus/Grafana usage metrics collected alongside billing to test the hypothesis that Golden Plate's bursty traffic favours serverless. Cost figures will be published once billing data for the serverless period exists — no savings percentage is claimed in advance.
- **Real application, not a demo:** server-side validation, moderated reviews, enquiry persistence with SNS notifications (verified end-to-end with a live POST returning 201), health/version endpoints, and CloudWatch alarms.

## Overview

Golden Plate Catering is a client-facing catering website with public service and menu pages, review moderation, and enquiry submission. This v2 release represents the serverless architecture direction, using CloudFront and private S3 for the website, API Gateway and Lambda for application APIs, DynamoDB for application data, Cognito for administrator authentication, and SNS for notifications.

The serverless stack is live and fully deployed through the manual-gated `Deploy v2 serverless` workflow, but it is a parallel deployment: public DNS still points to the EC2 site and will remain there until serverless functionality and user acceptance are confirmed over a measured test period. Both stacks are kept running side by side — v1 as the known-good public production site and rollback target, v2 for verification — and no cutover is claimed until that test window completes.

The v2 stack was deployed from `main` on 27–28 November 2026 via the gated pipeline (verify → security scan → reviewed Terraform plan → apply → Lambda publish → static sync → health check). Post-deployment verification against the live environment: `/` returns 200 over HTTP/2, `/api/health` reports `status: ok` with `persistence: dynamodb`, an unauthenticated admin call is rejected with 401, and a live enquiry POST is persisted and acknowledged with 201.

## v2 architecture

```mermaid
flowchart LR
    User[Visitor / Client / Admin] --> CDN[CloudFront]
    CDN --> S3[Private S3 Website Bucket]
    CDN --> API[API Gateway HTTP API]

    API --> R1[Lambda: reviews-read]
    API --> R2[Lambda: review-submit]
    API --> R3[Lambda: enquiry-submit]
    API --> R4[Lambda: admin]

    R1 --> DDB[(DynamoDB)]
    R2 --> DDB
    R3 --> DDB
    R4 --> DDB
    R3 --> SNS[SNS Enquiry Notifications]

    User --> Cognito[Cognito User Pool]
    Cognito -->|JWT authorizer| API
    GH[GitHub Actions] -->|OIDC| DeployRole[AWS Deploy Role]
    DeployRole --> S3
    DeployRole --> CDN
```

## Application capabilities

- Public pages for services, menu, work, reviews, contact, and privacy.
- Server-side validation for submitted reviews and enquiries.
- Review moderation with owner-only authorization.
- Enquiry persistence and optional SNS email notifications.
- CloudFront delivery with a private S3 origin, security headers, and API routing.
- Lambda concurrency bounds and CloudWatch alarms for key failure signals.

## Deployment status and prerequisites

Terraform defines the parallel serverless resources in `terraform/serverless.tf`. Before production deployment:

1. Review and set the serverless Terraform inputs in a protected runtime configuration: enable the stack, choose an available S3 bucket name and Cognito domain prefix, set the eventual public site URL, and provide approved notification/alert addresses.
2. Build the Lambda archive with `npm run package:serverless` and verify the intended source and dependencies are included.
3. Establish the serverless GitHub Actions environment and OIDC trust. The Terraform trust policy is scoped to the `serverless-production` GitHub environment; it is separate from the existing EC2 `production` deployment.
4. Review the full Terraform plan for costs, existing-resource changes, state handling, and data-retention behavior. Do not apply a serverless plan that replaces or destroys v1 resources as part of initial provisioning.
5. Deploy the static assets and API, test health and user flows, confirm SNS subscriptions, and migrate/validate any production reviews, enquiries, and administrator accounts before changing public traffic.
6. Perform an approved DNS/domain cutover only after the v2 environment passes acceptance checks. Keep a documented rollback route to v1.

The repository does not currently have a separate serverless deploy workflow, and a successful production cutover is not claimed in this README. The classic `Production deployment` workflow targets the EC2 application and must not be mistaken for a v2 deployment workflow.

### v1 pipeline status

The v1 `Production deployment` workflow is green end to end as of 29 November 2026, after resolving the OIDC/deployment-role incident described below. The `production` environment carries `AWS_ROLE_ARN`, `AWS_REGION`, `AWS_DEPLOYMENT_BUCKET` and `EC2_INSTANCE_ID`, and a `MONITORING_INSTANCE_ID` advisory scrape check runs after a successful release. The dedicated `monitoring/README.md` now covers observability for **both** stacks: v1 via the authenticated `/metrics` endpoint plus Node/Blackbox exporters, and v2 via CloudWatch alarm signals (Lambda errors/throttles, API 5xx, DynamoDB capacity) on the same Alertmanager routing — one operator view across both architectures.

## Cost notes

AWS billing data checked on 4 November 2026 showed a $1/month account budget, $0 actual account spend, and a $44.672 account-wide forecast. Cost Explorer showed $0 billed EC2 compute for `eu-west-1` during August–October 2026, while AWS Pricing lists the live v1 Linux `t3.micro` at $0.0114/hour (about $8.32 for 730 hours). These are account-level billed data and a gross EC2 compute list-price component, not a Golden Plate total-cost comparison.

**Measured comparison window:** v1 has been running continuously since 27 October 2026. The serverless stack is now live and will be run for the **same period** so the two architectures are compared over an identical time window with real traffic on both. When that window closes, the billing data from both stacks will be calculated side by side and published here — no savings figure is claimed in advance. The Prometheus/Grafana stack (see `monitoring/README.md`) is deliberately collecting usage-pattern metrics — request rates, enquiry/review submission volume, Lambda concurrency, DynamoDB consumed capacity, v1 host utilization — during this window, so the cost comparison will be paired with evidence of actual demand. That matters because the working hypothesis is that Golden Plate's traffic is sporadic and bursty, the pattern where serverless wins on cost: a small catering business does not generate the steady, dense traffic that justifies an always-on EC2 box. The metrics will either support that theory or refute it, and the final architecture recommendation will follow the data either way.

## The OIDC deployment-role incident (documented for future reference)

The v1 `Production deployment` workflow failed for weeks before its root cause was found. The failure looked like a permissions problem and was investigated like one, but it turned out to be an application-layer bug with an operational footgun on top. Recording the full trail here because the investigation itself is the transferable lesson.

### Symptom

Every run failed at `Configure AWS credentials with GitHub OIDC` with `Not authorized to perform sts:AssumeRoleWithWebIdentity`. The role existed, the OIDC provider existed, the trust policy looked correct — so the first instinct (wrongly) was to widen the trust policy.

### Investigation steps

1. **Read the trust policy, not just the workflow.** Confirmed via `aws iam get-role` that `aud` and `sub` conditions matched what the workflow emitted. They did. That ruled out the obvious.
2. **Decode the actual token.** Added a temporary `oidc-debug` workflow that fetches and decodes the OIDC token at runtime and prints its `aud`/`sub` claims. This is the single most useful step: it replaced assumption with observation.
3. **Trace the role through the pipeline.** The workflow assumes two roles in sequence — the Terraform role for planning, then a least-privilege deploy role for publishing. Checking `sts get-caller-identity` output inside each step showed the *first* assumption succeeded; the failure was on the second role.
4. **Compare code with live state.** `terraform/github-deploy-role.tf` declared the role, but the role did not exist in the AWS account — the file had been added to the repo after the last successful apply and never deployed. The pipeline was pointing at a role that Terraform had defined but never created.
5. **Create the role, re-run, hit the next failure.** With the role created and the workflow re-run, the OIDC step went green and the failure moved downstream to the SSM deployment step — which is where the *real* bug was hiding.
6. **Follow the host-side trail.** The SSM command failed with no useful error. Replaying the deploy script manually over SSM, then running it under `bash -x`, showed the script dying silently right after reading the previous release version. Root cause: `deploy-release.sh` ran `sed` against `/etc/golden-plate/release.env` under `set -Eeuo pipefail` with stderr discarded — on a host where that file did not yet exist, `sed`'s read error killed the script with no message. Fixed with an `|| true` guard.
7. **Re-run, hit the third failure.** The service started but did not listen. `journalctl` showed `Type=simple` exiting 0 within a second. An `strace` attached to the unit showed the node process executing cleanly but never calling `bind()` or `listen()` — it imported the whole server module and exited without starting anything.
8. **Read the source guard.** `server.mjs` only calls `listen()` when `path.resolve(process.argv[1])` equals `fileURLToPath(import.meta.url)`. The systemd unit executes via `/opt/golden-plate/current/server.mjs`, where `current` is a **symlink** to the immutable release directory. `path.resolve` does not follow symlinks, but `import.meta.url` resolves to the real path — so the two never matched on the host, while every local test (running from inside the release directory) matched trivially. The fix compares `fs.realpathSync()` on both sides so symlinked release paths behave like direct paths.

### Fix and lessons

Three commits fixed it: the missing IAM role (deployed via CLI as an interim reconciliation, with Terraform state to be refreshed), the `sed` crash guard, and the `realpath` comparison in the listen guard. The transferable lessons:

- **A failing OIDC step can mask the real bug.** Fix the identity layer, but expect the pipeline's next weakness to surface immediately — budget for a cascade, not a single fix.
- **Decode tokens and trace syscalls rather than inferring.** The `oidc-debug` workflow and `strace` under systemd turned a multi-day mystery into two one-line fixes.
- **Symlink-based immutable release layouts break naive path comparisons.** Any script comparing `process.argv[1]` to a module path must normalize through `realpath` first.
- **`set -Eeuo pipefail` + suppressed stderr makes scripts fail silently.** If a step's failure is supposed to be diagnosable, its error output must reach the journal or the workflow log.

The production environment variables (`AWS_ROLE_ARN`, `AWS_REGION`, `AWS_DEPLOYMENT_BUCKET`, `EC2_INSTANCE_ID`) are now configured on the GitHub `production` environment, and the v1 pipeline is green end to end: build → OIDC → SSM release → public health/version verification → Prometheus scrape advisory check.

## CI and security checks

Pull requests and `main` pushes run application syntax checks, build validation, and tests. CI also runs Trivy scans against the repository filesystem (vulnerability, IaC misconfiguration, and secret checks) and the built container image; CRITICAL/HIGH findings with fixes available fail the pipeline. Container publication waits for successful test/security and image-build jobs.

The scanner image is pinned to an immutable digest and Trivy version 0.69.3, avoiding reliance on mutable scanner tags after the documented 2026 Trivy supply-chain incident. See the [Trivy security advisory](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23). A local Trivy IaC/secret scan found two existing findings in the v1 Terraform: unrestricted outbound security-group traffic (CRITICAL) and S3 SSE-S3 rather than a customer-managed KMS key (HIGH). These findings were not suppressed; the scan exits nonzero. Resolve them or make a reviewed, documented exception before treating the security gate as passing.

## Development and validation

Requirements: Node.js 22 (Node.js 20 or newer is supported) and npm.

```sh
npm ci
npm run check
npm run build
npm test
npm run package:serverless
```

## Repository layout

- `public/`, `assets/` — website interface and supplied media.
- `lambda/` — serverless API handlers.
- `terraform/` — v1 and optional v2 infrastructure definitions.
- `scripts/` — packaging and deployment tooling.
- `test/` — application and handler tests.
- `monitoring/` — observability stack documentation and configuration covering both the v1 EC2 stack and the v2 serverless stack.
