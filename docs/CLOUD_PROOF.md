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
| 2026-12-12T20:52:08Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49024757817) | `eef8aacaa3be` |
| 2026-12-12T20:52:20Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49024757817) | `eef8aacaa3be` |
| 2026-12-12T20:52:14Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49024757817) | `eef8aacaa3be` |
| 2026-12-13T20:01:55Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49156831595) | `cd2df86beb58` |
| 2026-12-13T20:01:52Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49156831595) | `cd2df86beb58` |
| 2026-12-13T20:01:53Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49156831595) | `cd2df86beb58` |
| 2026-12-14T22:54:11Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49413483024) | `2d8b79109dd2` |
| 2026-12-14T22:54:13Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49413483024) | `2d8b79109dd2` |
| 2026-12-14T22:54:08Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49413483024) | `2d8b79109dd2` |
| 2026-12-16T01:21:07Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49691799785) | `98b3f4d43e68` |
| 2026-12-16T01:21:10Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49691799785) | `98b3f4d43e68` |
| 2026-12-16T01:21:10Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49691799785) | `98b3f4d43e68` |
| 2026-12-16T16:05:15Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49841004455) | `22648d7c8a35` |
| 2026-12-16T16:05:09Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49841004455) | `22648d7c8a35` |
| 2026-12-16T16:05:14Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/49841004455) | `22648d7c8a35` |
| 2026-12-17T11:46:20Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50045238346) | `b4ac96d621ff` |
| 2026-12-17T11:46:36Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50045238346) | `b4ac96d621ff` |
| 2026-12-17T11:46:27Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50045238346) | `b4ac96d621ff` |
| 2026-12-18T11:27:27Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50285544540) | `b6bff3fb337c` |
| 2026-12-18T11:27:20Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50285544540) | `b6bff3fb337c` |
| 2026-12-18T11:27:27Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50285544540) | `b6bff3fb337c` |
| 2026-12-19T05:24:16Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50448544019) | `e87de679d864` |
| 2026-12-19T05:24:20Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50448544019) | `e87de679d864` |
| 2026-12-19T05:24:23Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50448544019) | `e87de679d864` |
| 2026-12-20T05:23:06Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50585546173) | `9087d98c2839` |
| 2026-12-20T05:23:38Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50585546173) | `9087d98c2839` |
| 2026-12-20T05:23:11Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50585546173) | `9087d98c2839` |
| 2026-12-21T05:26:01Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50735035211) | `97d300263e15` |
| 2026-12-21T05:26:01Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50735035211) | `97d300263e15` |
| 2026-12-21T05:26:04Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50735035211) | `97d300263e15` |
| 2026-12-22T05:25:12Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50980622464) | `77635f086472` |
| 2026-12-22T05:25:22Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50980622464) | `77635f086472` |
| 2026-12-22T05:25:27Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/50980622464) | `77635f086472` |
| 2026-12-23T05:23:45Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/51255614577) | `258a281babba` |
| 2026-12-23T05:23:44Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/51255614577) | `258a281babba` |
| 2026-12-23T05:23:44Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/51255614577) | `258a281babba` |
| 2026-12-24T05:23:52Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/51517143304) | `cd179c4e59b2` |
| 2026-12-24T05:23:48Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/51517143304) | `cd179c4e59b2` |
| 2026-12-24T05:23:54Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/51517143304) | `cd179c4e59b2` |
| 2026-12-25T05:24:17Z | `aws` | `na-east` | RED | [run](https://github.com/kwameasare/loop/actions/runs/51731403025) | `60be1a9179be` |
| 2026-12-25T05:24:20Z | `azure` | `eu-west` | RED | [run](https://github.com/kwameasare/loop/actions/runs/51731403025) | `60be1a9179be` |
| 2026-12-25T05:24:08Z | `gcp` | `apac-sg` | RED | [run](https://github.com/kwameasare/loop/actions/runs/51731403025) | `60be1a9179be` |
<!-- CLOUD_PROOF_HISTORY:END -->

## Evidence sources

- [cross-cloud-smoke workflow](../.github/workflows/cross-cloud-smoke.yml)
  runs the live nightly marks.
- [Cloud portability architecture](../loop_implementation/architecture/CLOUD_PORTABILITY.md)
  defines the service mapping and two-cloud rule.
- [ADR-016](../loop_implementation/adrs/README.md#adr-016--cloud-agnostic-by-default)
  records the no-lock-in decision.
