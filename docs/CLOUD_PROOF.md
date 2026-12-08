# Cloud portability proof

Loop publishes this page so operators can see which deployment primitives are
portable across the supported clouds and whether the nightly smoke is still
green.

The matrix tracks the customer-visible capability, not the vendor product
name. Implementation details live in
[CLOUD_PORTABILITY.md](../loop_implementation/architecture/CLOUD_PORTABILITY.md).

## Capability matrix

| Capability | AWS | Azure | GCP | Alibaba Cloud | OVHcloud | Hetzner | Self-host |
|------------|-----|-------|-----|---------------|----------|---------|-----------|
| Kubernetes deploy | EKS | AKS | GKE | ACK | Managed Kubernetes | HCloud + k3s | k3s / kubeadm |
| Postgres | RDS PostgreSQL | Azure PostgreSQL Flexible | Cloud SQL PostgreSQL | ApsaraDB RDS | Managed Postgres | Managed Postgres | CloudNativePG |
| Redis | ElastiCache | Azure Cache for Redis | Memorystore | Tair / ApsaraDB Redis | Managed Redis | Redis operator | Redis operator |
| Object storage | S3 | Blob Storage | Cloud Storage S3 interop | OSS S3 interop | S3-compatible object store | MinIO | MinIO |
| KMS | AWS KMS | Key Vault | Cloud KMS | Alibaba KMS | Vault Transit | Vault Transit | Vault Transit |
| Secrets | Secrets Manager | Key Vault Secrets | Secret Manager | KMS Secret | Vault | Vault | Vault |
| Edge / CDN / WAF | CloudFront + WAF | Front Door + WAF | Cloud CDN + Armor | DCDN + WAF | Cloudflare | Cloudflare | Cloudflare / Envoy |
| Email | SES | Communication Services | partner SMTP | DirectMail | SMTP relay | SMTP relay | SMTP relay |
| Telemetry storage | ClickHouse on k8s | ClickHouse on k8s | ClickHouse on k8s | ClickHouse on k8s | ClickHouse on k8s | ClickHouse on k8s | ClickHouse Helm |

## Nightly smoke marks

`cross-cloud-smoke` appends one row per checked cloud on its nightly schedule.
GREEN means the Helm install and first-turn runtime smoke passed for that
cloud label. RED means the job produced a failed, skipped, cancelled, or timed
out mark and paged on-call from the same workflow.

| Checked at (UTC) | Cloud | Region | Mark | Run | Commit |
|------------------|-------|--------|------|-----|--------|
<!-- CLOUD_PROOF_HISTORY:BEGIN -->
| 2026-11-25T05:24:39Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/45553258584) | `d93b77b72608` |
| 2026-11-25T05:24:28Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/45553258584) | `d93b77b72608` |
| 2026-11-25T05:24:32Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/45553258584) | `d93b77b72608` |
| 2026-11-26T05:24:17Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/45761261241) | `7d230399d8e3` |
| 2026-11-26T05:24:12Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/45761261241) | `7d230399d8e3` |
| 2026-11-26T05:24:23Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/45761261241) | `7d230399d8e3` |
| 2026-11-27T05:24:26Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/45945528408) | `9bd98731af72` |
| 2026-11-27T05:24:36Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/45945528408) | `9bd98731af72` |
| 2026-11-27T05:24:23Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/45945528408) | `9bd98731af72` |
| 2026-11-28T05:23:46Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46111843115) | `e857d71fec7d` |
| 2026-11-28T05:23:49Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46111843115) | `e857d71fec7d` |
| 2026-11-28T05:23:44Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46111843115) | `e857d71fec7d` |
| 2026-11-29T05:23:39Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46228880980) | `8d272debcec2` |
| 2026-11-29T05:23:32Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46228880980) | `8d272debcec2` |
| 2026-11-29T05:23:37Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46228880980) | `8d272debcec2` |
| 2026-11-30T05:26:36Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46359507506) | `8cd72920574a` |
| 2026-11-30T05:26:29Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46359507506) | `8cd72920574a` |
| 2026-11-30T05:26:40Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46359507506) | `8cd72920574a` |
| 2026-12-01T05:31:30Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46583458990) | `7bb3445dc35e` |
| 2026-12-01T05:31:25Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46583458990) | `7bb3445dc35e` |
| 2026-12-01T05:31:26Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46583458990) | `7bb3445dc35e` |
| 2026-12-02T05:30:40Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46817516345) | `8ed92f3c55de` |
| 2026-12-02T05:30:52Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46817516345) | `8ed92f3c55de` |
| 2026-12-02T05:30:45Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/46817516345) | `8ed92f3c55de` |
| 2026-12-03T05:31:20Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47043071213) | `32445d50f291` |
| 2026-12-03T05:31:23Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47043071213) | `32445d50f291` |
| 2026-12-03T05:31:29Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47043071213) | `32445d50f291` |
| 2026-12-04T05:25:05Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47273576846) | `597235f9a37d` |
| 2026-12-04T05:25:06Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47273576846) | `597235f9a37d` |
| 2026-12-04T05:25:02Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47273576846) | `597235f9a37d` |
| 2026-12-05T14:29:43Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47530749964) | `5be6adf8939d` |
| 2026-12-05T14:29:39Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47530749964) | `5be6adf8939d` |
| 2026-12-05T14:30:01Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47530749964) | `5be6adf8939d` |
| 2026-12-06T14:30:51Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47661179097) | `ccc8ce96f7d4` |
| 2026-12-06T14:30:48Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47661179097) | `ccc8ce96f7d4` |
| 2026-12-06T14:30:57Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47661179097) | `ccc8ce96f7d4` |
| 2026-12-07T17:13:20Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47875881852) | `ed8d768697f7` |
| 2026-12-07T17:13:21Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47875881852) | `ed8d768697f7` |
| 2026-12-07T17:14:02Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/47875881852) | `ed8d768697f7` |
| 2026-12-08T16:52:27Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/48111146529) | `aa440b553224` |
| 2026-12-08T16:52:28Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/48111146529) | `aa440b553224` |
| 2026-12-08T16:52:27Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/48111146529) | `aa440b553224` |
<!-- CLOUD_PROOF_HISTORY:END -->

## Evidence sources

- [cross-cloud-smoke workflow](../.github/workflows/cross-cloud-smoke.yml)
  runs the live nightly marks.
- [Cloud portability architecture](../loop_implementation/architecture/CLOUD_PORTABILITY.md)
  defines the service mapping and two-cloud rule.
- [ADR-016](../loop_implementation/adrs/README.md#adr-016--cloud-agnostic-by-default)
  records the no-lock-in decision.
