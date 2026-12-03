# Monitoring and observability operations

This guide describes the monitoring configuration in this directory, its intended coverage, deployment prerequisites, secure access model, and validation steps. It distinguishes configuration in Git from services verified as running.

## Current status

| Component / capability | Repository evidence | Deployment or runtime status in this review |
| --- | --- | --- |
| Prometheus, Grafana, Alertmanager, Node Exporter, Blackbox Exporter | Defined in `docker-compose.yml` with configuration, rules, and dashboards | Monitoring README reports a prepared stack for a separate approved host; no deployment/runtime proof was available here. |
| Production application Prometheus scrape | HTTPS `/metrics` scrape with bearer-token file configured | Application endpoint is token-gated in code; token provisioning and successful scrape are unverified. |
| Production EC2 Node Exporter | File-discovery target file exists but contains an empty list; install script is provided | Not currently configured as a scrape target in tracked target data; service installation/runtime is unverified. |
| Public HTTP probes | Blackbox targets in Prometheus config | Probes are configured for Version 1 homepage and health endpoint. Successful probe history is unavailable. The Version 2 CloudFront probe is not present in the current `prometheus.yml`. |
| Serverless CloudWatch alarms/log groups | Declared in `terraform/serverless-stack/main.tf` | Configuration exists; deployed resources, alarm state, and SNS delivery are unverified. |
| Slack alert and deployment notifications | Alertmanager webhook-file configuration and optional GitHub deployment secret usage | Webhook values, provisioning, and delivery tests are unavailable; delivery is not claimed. |
| Grafana dashboards | Five JSON dashboard files and file provisioning config | Dashboard definitions exist; Grafana availability and dashboard rendering are unverified. |

The repository's earlier operational notes say the existing application host is a small Ubuntu EC2 instance and that the monitoring containers should not be colocated with it. Treat the proposed separate monitoring host and its recurring charge as requiring approval; no live host inventory was accessible in this review.

## Monitoring architecture

The configuration is intended to monitor Version 1 (the public EC2-backed site) and selected serverless signals via AWS CloudWatch. Prometheus runs on a separate monitoring host, scraping its own Node Exporter, the authenticated Version 1 application metrics endpoint, and Blackbox probes of the Version 1 public homepage and `/api/health`. A file-discovery target can be populated for a private production Node Exporter after approved host/network configuration.

```mermaid
flowchart LR
  Site[Version 1 public site] -->|HTTPS homepage and health| Blackbox[Blackbox Exporter]
  App[Version 1 /metrics] -->|HTTPS bearer token| Prometheus
  Host[EC2 Node Exporter - pending target/service verification] --> Prometheus
  Blackbox --> Prometheus
  LocalNode[Monitoring host Node Exporter] --> Prometheus
  Prometheus --> Grafana[Grafana dashboards]
  Prometheus --> Alertmanager[Alertmanager]
  Alertmanager -. configured Slack webhook .-> Slack[Operations channel]
  V2[Version 2 AWS services] --> CW[CloudWatch logs and metrics]
  CW --> Alarms[Terraform-declared alarms]
  Alarms --> SNS[Configured SNS topic/subscription]
```

The current Prometheus scrape configuration does **not** include the CloudFront URL or serverless metrics. Serverless monitoring is configured separately through CloudWatch log groups and alarms in Terraform. Do not interpret the aspirational dual-version diagram or README prose as evidence that Version 2 telemetry is currently scraped by Prometheus.

Prometheus, Grafana, and Alertmanager publish ports only on `127.0.0.1` in Compose. The intended remote access path is AWS Systems Manager (SSM) port forwarding; do not expose ports 3000, 9090, 9093, 9100, or 9115 to the public internet.

## Component responsibilities and signals

- **Prometheus:** scrapes every 30 seconds; configured for 14-day time retention and a 5 GB storage cap, persistent volume, recording rules, and alert evaluation.
- **Grafana:** reads the provisioned Prometheus data source and JSON dashboards. Definitions are in `grafana/dashboards/`; they are not proof that a Grafana instance is deployed.
- **Alertmanager:** groups warning/critical alerts, sends firing and resolved notifications to a configured Slack webhook file, and inhibits related warnings when a critical alert exists. Delivery needs a provisioned webhook and test.
- **Node Exporter:** Compose config collects monitoring-host metrics. A separate install script and file-discovery slot are provided for production-host metrics; current tracked target list is empty.
- **Blackbox Exporter:** configured HTTPS GET checks for Version 1 `/` and `/api/health` requiring HTTP 200 and TLS.
- **Application metrics:** token-protected `GET /metrics` exports normalized HTTP method/route/status counts, failures and duration histograms, aggregate review/enquiry event counts, release/version information, and release outcomes. It intentionally does not use customer names, contacts, IDs, or arbitrary request paths as metric labels.
- **CloudWatch:** serverless Terraform declares Lambda/API log groups and alarms for function errors/throttles and API 5xx responses, with SNS actions. The configured alarm thresholds are in `terraform/serverless-stack/main.tf`; their current state and notification delivery are unknown.
- **Slack:** distinct optional integration points exist for Alertmanager operations and GitHub deployment outcomes. A secret reference/configuration is not evidence of successful notification delivery.

Prometheus alert rules include failed public HTTP probes (3 minutes), unavailable application metrics (5 minutes), host exporter availability (5 minutes), high CPU (>85% for 15 minutes), memory (>90% for 10 minutes), root filesystem usage (>85% for 10 minutes), 5xx ratio (>5% for 10 minutes), request p95 latency (>1.5 seconds for 10 minutes), and TLS expiry within 14 days. Some host-dependent alerts cannot provide useful signal until the corresponding exporter target is deployed and reachable.

## Dashboards

The repository provisions five dashboards by file:

| Dashboard | Intended coverage | Readiness caveat |
| --- | --- | --- |
| Infrastructure Overview | CPU, memory, filesystem, network and load | Production host panels require its exporter to be installed and target configured. |
| Application Performance | Request rate, error ratio and latency | Requires successful authenticated application scrapes and sufficient observations. |
| Availability and Uptime | HTTP probe success, response and TLS/DNS signals | Current targets cover the EC2 site only; not evidence of a live dashboard. |
| Deployment and Release Overview | Application version and release/rollback metrics | Depends on application metrics scrape and persisted deployment state. |
| Business Activity | Aggregate enquiry/review submissions | Aggregates are submission events, not visitor, booking, or revenue analytics. |

Google Analytics and Search Console are not configured here.

## Prerequisites and deployment

Deployment is for an approved, separate monitoring host. The Compose configuration has approximately 1.25 GiB of configured container memory limits (excluding the operating system) and 1.55 CPU shares worth of caps; the existing monitoring notes recommend starting with a 4 GiB host. Validate capacity and cost before provisioning. Prerequisites include Docker Engine and the Compose plugin, SSM-managed host and instance role, VPC connectivity, an appropriately restricted security group, and approval for recurring charges.

From the `monitoring/` directory, after provisioning the host and creating the secret files described below:

```sh
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
```

Compose declares restart policies and named data volumes; this does not prove reboot recovery has been tested. Run `docker compose config --quiet` before startup to catch missing configuration/secrets. Do not commit the `monitoring/secrets/` files.

The following SSM forwarding example opens Grafana locally. Keep the session open while accessing `http://127.0.0.1:3000`:

```sh
aws ssm start-session \
  --target "$MONITORING_INSTANCE_ID" \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["3000"],"localPortNumber":["3000"]}' \
  --region "$AWS_REGION"
```

Use equivalent sessions with remote/local port `9090` for Prometheus or `9093` for Alertmanager. Ensure the caller is authorized for SSM and the instance is managed by Systems Manager. The application metrics endpoint remains closed unless `METRICS_TOKEN` is configured.

### Secret handling

| Secret location | Purpose | Documented controls |
| --- | --- | --- |
| Application host `/etc/golden-plate/metrics.env` | `METRICS_TOKEN` for the application endpoint | Root-owned, mode `0600`; provision through approved access. |
| `monitoring/secrets/app_metrics_token` | Prometheus bearer token (must match application value) | Mode `0600`; never commit or print it. |
| `monitoring/secrets/slack_alerts_webhook` | Alertmanager operational notifications | Restrict file access to the container/process as configured; webhook is sensitive. |
| `monitoring/secrets/grafana_admin_password` | Grafana bootstrap credential | The existing setup notes specify owner `root`, group `472`, mode `0440`. |
| GitHub Environment/repository secret `SLACK_DEPLOYMENT_WEBHOOK_URL` | Optional deployment notifications | Store in GitHub secret settings, never workflow logs or repository variables. |

Never place secret values in command-line arguments, Terraform outputs, Git, metric labels, dashboard variables, or logs. Rotate the application token at both endpoints as one controlled change, then confirm Prometheus can scrape. Rotate webhook/password secrets through authorized secret stores and verify only with an approved test, not by displaying their values. No rotation or delivery test was performed during this review.

## Validation and troubleshooting

Run commands from the `monitoring/` directory unless indicated. These are diagnostic steps; they do not prove the remote stack is present.

### Containers do not start or keep restarting

```sh
docker compose config --quiet
docker compose ps
docker compose logs --since=30m prometheus alertmanager grafana node-exporter blackbox-exporter
```

Check for missing secret files, invalid YAML, host resource pressure, volume permissions, and container exit status. Do not paste secret-bearing output into tickets or public logs. Restart only the affected service after diagnosing its cause; avoid deleting named volumes as a first response.

### Prometheus targets are down or application metrics are missing

Through an authorized SSM port-forward session to port 9090, inspect Prometheus `Status > Targets` or query its targets endpoint:

```sh
curl -fsS http://127.0.0.1:9090/-/healthy
curl -fsS http://127.0.0.1:9090/api/v1/targets
```

For the application target, check the `production-app` target error, HTTPS reachability, and that the root-protected application token matches `monitoring/secrets/app_metrics_token`. Confirm `METRICS_TOKEN` is configured on the application and that the scrape target is the intended public host. Do not expose the metrics endpoint publicly just to test it. If target is absent, review `prometheus/prometheus.yml`; configuration in Git alone does not install a target or start Prometheus.

### Blackbox probe fails

Inspect the `production-http` targets and probe result (`probe_success`, `probe_http_status_code`, `probe_duration_seconds`, and TLS expiry metrics). Check DNS, TLS validity, HTTPS reachability, and whether the endpoint returns the configured expected HTTP 200. Probe failure means the probe failed from the monitoring host's network path; confirm the public endpoint independently before diagnosing application downtime.

### CloudWatch alarm or email issue

In the relevant AWS account/region, inspect the alarm state and metric dimensions for Lambda `Errors`/`Throttles` and API Gateway `5xx`, then inspect the associated SNS topic and subscription confirmation. Terraform declares alarms, but missing data, unconfirmed subscriptions, or absent resources can prevent notifications. Do not claim successful delivery without a controlled test.

### Grafana is inaccessible

Confirm the SSM session is active, local port 3000 is not already occupied, and `docker compose ps grafana` reports the service running. Check logs and secret-file ownership/permissions. Access the local forwarded address only; do not open public security-group ingress.

### Alertmanager does not notify

Inspect Alertmanager logs and active alerts through the authorized 9093 port-forward. Verify the webhook file exists and its configured value is valid without printing it. Confirm route labels match the configured warning/critical routes, and use an approved synthetic alert/channel to test firing and recovery. No delivery test is established by the repository configuration alone.

### SSM connection failure

Verify the instance ID and region, caller SSM permissions, instance SSM agent/managed status, instance role, and outbound connectivity to Systems Manager endpoints. Check that the selected port-forwarding document is available for the account/region. Do not substitute public ingress as a workaround.

## Retention, backups, resources, and costs

Prometheus is configured for at most 14 days or 5 GB of TSDB data; Alertmanager local data retention is set to 120 hours. Grafana, Prometheus, and Alertmanager use named volumes. These are local persistence settings, not a backup or disaster-recovery guarantee. Plan encrypted, access-controlled backups before host replacement, and confirm restoration procedures. The current repository does not establish that backups or reboot recovery have been tested.

The existing Compose caps total about 1.25 GiB RAM and 1.55 CPU across five containers before host OS overhead. A separate host avoids adding this load to the small application instance. AWS costs may include EC2, EBS, data transfer, logs, and any paid services; no verified monitoring-host bill or live host size is available, so no cost amount is stated. Confirm budget and approval before provisioning.

## Limitations and next steps

1. Confirm with authorized AWS read-only inventory whether the monitoring host and serverless resources exist and record deployment/runtime evidence.
2. If approved, provision and validate the separate monitoring host, secret files, SSM-only access, container health, and reboot persistence.
3. Decide whether production EC2 Node Exporter is needed; approve its private network rule and host service before populating the empty discovery target.
4. Provision and test the application metrics token; verify safe metric labels and target health.
5. Test operational Slack and GitHub deployment notifications through approved test channels.
6. Decide explicitly whether Version 2 needs CloudWatch dashboards/alarms only or should also receive an external blackbox probe; current Prometheus config does not probe it.
7. Collect comparable cost and service observations before making an architecture recommendation.

Until these checks are completed, monitoring components and integrations should be described as configured or prepared—not operationally verified.
