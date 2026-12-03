# Golden Plate Catering

A real client website for a catering business, with public service, food and work galleries, guest reviews, and an enquiry flow. This project covers the full delivery lifecycle: application development, AWS infrastructure, deployment automation, operational safeguards, and evaluation of a second architecture alongside the established site.

Two deployment versions are represented in the repository. The EC2-backed site remains the configured public production endpoint; the CloudFront serverless site is a separate parallel deployment used for evaluation. The serverless deployment workflow explicitly avoids changing Version 1 or migrating public DNS. The repository records both deployments as live, but this review did not have read-only AWS access or a direct runtime probe to independently verify their current state.

## Live deployments and status

| Version | Endpoint | Architecture | Role and verification status |
| --- | --- | --- | --- |
| **Version 1 — EC2** | [goldenplatecatering.duckdns.org](https://goldenplatecatering.duckdns.org/) | Nginx and Node.js on Ubuntu EC2; MongoDB Atlas | Established public production endpoint configured by the production workflow. The repository identifies this as the public site. Live DNS and runtime were not independently queried during this review. |
| **Version 2 — serverless** | [dzt6bevv9qr68.cloudfront.net](https://dzt6bevv9qr68.cloudfront.net/) | CloudFront, private S3, API Gateway HTTP API, Lambda and DynamoDB | Parallel evaluation deployment, reported live in the repository. Public DNS cutover is not claimed; the deployment workflow states Version 1 remains unchanged. Current CloudFront and API health were not independently verified. |

The parallel arrangement lets the serverless implementation be deployed and assessed without redirecting the public site or making a migration decision based only on architecture assumptions. It supports validation of user flows, operational signals, and comparable cost evidence before any separately approved cutover. The two versions are not assumed to have identical runtime configuration or acceptance status.

## Engineering highlights

- **Two distinct AWS architectures:** the established EC2/Atlas service and a separately state-managed serverless implementation coexist without a shared Terraform state boundary.
- **Controlled delivery:** the EC2 workflow packages commit-specific immutable releases, deploys through Systems Manager (SSM), checks public health and release version, and can request rollback on verification failure. Serverless deployment is manual, uses a reviewed Terraform plan artifact, and applies a v2-only plan policy.
- **Short-lived CI AWS identity:** GitHub Actions uses OpenID Connect (OIDC) role assumption rather than stored long-lived AWS access keys.
- **Application workflows:** enquiry intake and status tracking, moderated reviews, and owner-only administration have separate application and Lambda implementations.
- **Security and operations:** the CI pipeline runs Trivy source/dependency/IaC/secret scans and scans the built container image; application metrics use bounded labels and token-gated access; serverless alarms and an optional Prometheus/Grafana stack are configured in source.
- **Evidence-led architecture evaluation:** traffic, service behaviour, operations effort, and comparable billing data should inform the eventual architecture decision. The repository does not establish a completed cost comparison.

## Architecture

### Version 1 — established EC2 deployment

```mermaid
flowchart LR
    Visitor[Public visitor] --> Nginx[Nginx / HTTPS]
    Nginx --> App[Node.js systemd service]
    App --> Atlas[(MongoDB Atlas)]
    Actions[GitHub Actions] -->|OIDC; immutable release| S3[Private release bucket]
    Actions -->|SSM command| EC2[Ubuntu EC2]
    EC2 --> S3
```

Terraform declares the EC2 host, Elastic IP, VPC/security group, SSM instance role, private encrypted deployment-artifact bucket, secure parameters, and MongoDB Atlas resources. The web security group declares public TCP ingress on 80/443 only; the documented administration path is SSM. The source restricts outbound rules to TCP/443, rather than unrestricted egress.

### Version 2 — parallel serverless deployment

```mermaid
flowchart LR
    Visitor[Evaluation visitor] --> CF[CloudFront]
    CF -->|private origin access| S3[Private S3 site bucket]
    CF --> API[API Gateway HTTP API]
    API --> Read[Lambda: public reads]
    API --> Submit[Lambda: review and enquiry submissions]
    API --> Admin[Lambda: owner administration]
    Read --> DDB[(DynamoDB)]
    Submit --> DDB
    Submit --> SNS[SNS enquiry notification topic]
    Admin --> DDB
    Cognito[Cognito owner sign-in / JWT] --> API
    Actions[Manual GitHub Actions workflow] -->|OIDC + reviewed plan| TF[Isolated Terraform root]
    TF --> CF
    TF --> API
```

The isolated root at `terraform/serverless-stack/` defines CloudFront with a private S3 origin, HTTP API routing, four Lambda functions, DynamoDB, Cognito owner authorization, SNS topics, CloudWatch log groups and alarms, and deployment roles. The workflow is explicitly manual and gated; it runs tests and security scanning, plans and validates v2-only changes, then applies the saved plan and checks the deployment endpoint. This is repository configuration evidence, not proof every declared resource currently exists or is healthy.

The older `terraform/serverless.tf` also contains a serverless definition. The workflow targets the isolated `terraform/serverless-stack/` root; treat that isolated root and its workflow as the active deployment path, not both definitions as proof of deployed resources.

## Application functionality

The frontend is a static, client-rendered site with About, Services, Our Work, Food, Reviews, Contact, Privacy, and Owner pages. It presents business information, food and event media, and enquiry/review forms.

The Node.js service and Lambda handlers provide:

- `GET /api/health` and `GET /api/config`.
- Public approved-review reads and review submissions that begin in `pending` moderation state.
- Catering enquiry submissions, persistence, and administrator status updates. Submission is not a booking confirmation.
- Owner-only review and enquiry administration. Version 1 uses configured HTTP Basic credentials; Version 2 uses Cognito JWT authorization and checks owner-group membership in its handler.
- Input bounds and validation, request-size limits, basic in-memory submission throttling in the EC2 application, and security headers in the Node.js server / CloudFront configuration.
- Optional SNS notification publishing after a serverless enquiry is persisted. Delivery to an actual subscriber is not verified here.

Persistence differs by version: Version 1 uses MongoDB when `MONGODB_URI` is configured (with a JSON-file fallback for local use); Version 2 uses DynamoDB. Functionality and data are not represented as automatically synchronized between deployments.

## Delivery, security, and reliability

### CI and deployments

The `CI and container image` workflow runs Node syntax checks, build validation, and tests; runs Trivy filesystem scans for vulnerabilities, misconfiguration, and secrets at HIGH/CRITICAL severity while ignoring unfixed findings; builds a container and scans it; and publishes the image to GitHub Container Registry on `main`. A configured scan is not evidence that a recent scan had zero findings.

The EC2 production workflow runs checks and tests, packages a SHA-addressed archive, uploads it with checksum metadata, and sends a serialized SSM deployment. It verifies the public `/api/health` response and expected release version. On a post-deployment public verification failure, the workflow requests host rollback. These safeguards are implemented in workflow and scripts; this review did not execute a deployment or independently exercise rollback.

The serverless workflow (`.github/workflows/deploy-serverless.yml`) exists and is manually triggered with an explicit confirmation input. It requires the `serverless-production` environment, uses OIDC, validates configuration and account identity, saves a Terraform plan, rejects changes outside the v2 allowlist or destructive actions, applies the saved plan, publishes Lambda and static assets, invalidates CloudFront, and checks serverless health. Workflow configuration does not itself prove all external environment protections or live resources are present.

### Security controls in source

- GitHub Actions requests OIDC identity tokens and assumes dedicated AWS roles; the Terraform trust policies scope identity to repository/environment subjects.
- EC2 deployment artifacts are private and encrypted; application secrets are declared as SSM SecureString parameters, with the instance role scoped to required reads. The instance requires IMDSv2.
- Serverless S3 public access is blocked and CloudFront uses origin access control. The isolated Terraform root declares KMS encryption/key rotation, DynamoDB deletion protection and point-in-time recovery, Cognito multi-factor authentication, scoped Lambda permissions, WAF managed rules, and HTTPS/security headers.
- CI source/IaC/secret and image scanning is configured with Trivy. Do not infer a clean security posture or absence of vulnerabilities without a current scan report.

Security controls reduce specific risks but are not a claim of perfect security. Configuration and runtime verification remain necessary.

## Observability and operational status

The Node.js application exports Prometheus metrics when a metrics token is configured. The endpoint is closed (404) without the token. Metrics include request counts/durations with normalized route labels, aggregate submission counts, application version, and deployment outcomes; customer identifiers and arbitrary paths are not metric labels.

Serverless Terraform defines CloudWatch log groups and alarms for Lambda errors/throttles and API Gateway 5xx responses, routed to an SNS topic with optional email subscription. These declarations do not establish alarm delivery or subscription confirmation.

The separate `monitoring/` Docker Compose stack configures Prometheus, Grafana, Alertmanager, Node Exporter, and Blackbox Exporter, including local-only port bindings, 14-day Prometheus retention (5 GB cap), dashboards, and alert rules. The monitoring README reports that this stack is prepared for a separate approved host and that remote integration tests have not run. Therefore it is documented as **configured, not verified as deployed or operational**. See [Monitoring operations](monitoring/README.md).

## Cost and architecture evaluation

The project intentionally keeps both versions available for architectural evaluation, but there is no verified, comparable billing analysis in this repository. A useful comparison must use the same observation window and include fixed EC2 and monitoring-host charges, Atlas costs, serverless request and compute charges, DynamoDB usage, CloudFront transfer/requests, storage, logs, notifications, and operational effort. Traffic and latency/error observations should be considered alongside spend. Serverless is not assumed to be cheaper simply because it is serverless; the decision remains open until comparable billing evidence and functional acceptance are available.

## Local development and validation

Prerequisites: Node.js 22 is used in CI; the root package declares Node.js 20 or newer. Install dependencies and run the repository's existing checks:

```sh
npm ci
npm ci --prefix lambda
npm run check
npm run build
npm test
node --test test/serverless.test.mjs
```

For local development, set required values using `.env.example` as a reference, then run:

```sh
npm run dev
```

The local server defaults to `127.0.0.1:3000`. Without `MONGODB_URI`, it uses JSON files under `data/`; do not treat this local persistence mode as production configuration. `npm run package:serverless` builds the Lambda package; it does not deploy AWS resources. Production deployments are controlled by GitHub Actions and AWS configuration and should not be run as part of local development.

## Repository map

```text
public/                         Static site and frontend
assets/                         Site media
server.mjs                      Node.js HTTP application
lambda/src/handlers.mjs         Serverless API handlers
test/                           Node and serverless handler tests
scripts/                        Release packaging, deployment and rollback tools
terraform/                      EC2 and isolated serverless infrastructure roots
.github/workflows/              CI, EC2 deployment and serverless deployment
monitoring/                     Observability configuration and operations guide
```

## Engineering notes and current status

A documented EC2 deployment investigation traced failures across multiple layers: GitHub OIDC trust and role existence, SSM execution, and systemd process startup. The practical lesson was to follow evidence across identity claims, deployed IAM state, remote command output, service logs, and executable path behavior rather than assume that an authentication error explains every downstream failure. Current workflow and application code contain the resulting identity checks, failure reporting, and normalized path handling. This README does not claim that every past failure mode is impossible.

**Established in source:** core website/API functionality, EC2 and serverless infrastructure definitions, tests, CI security scanning, gated deployment workflows, and rollback logic for the EC2 release path.

**Reported live but not independently verified in this review:** the public EC2 site and parallel CloudFront site. The EC2 URL remains the configured public production target; no DNS cutover to Version 2 is claimed.

**Still requiring operational evidence:** current AWS resource inventory and health, end-to-end equivalence/acceptance of the two deployments, SNS subscriber delivery, latest scan results, monitoring-host deployment and alert delivery, and comparable cost data.

## Ownership

This is my first paid client project. I am responsible for engineering and maintaining the website and its delivery/infrastructure work represented in this repository.
