# Resilience, backup and disaster recovery

Availability is uptime; durability is data preservation. Multi-AZ protects against many AZ failures, not all regional failures or logical corruption. RPO measures acceptable data loss; RTO measures acceptable time to restore service. Derive requirements from business impact.

| DR strategy | Normal standby footprint | Relative recovery speed |
|---|---|---|
| Backup and restore | Minimal | Slowest |
| Pilot light | Core data/services | Faster |
| Warm standby | Reduced functional stack | Faster |
| Multi-site active-active | Live workloads in multiple sites | Potentially fastest, highest complexity |

Use immutable or isolated backups, cross-account and cross-region copies when needed, documented restore procedures and regular recovery tests. AWS Backup centralizes supported resource schedules, vaults and lifecycle policies; verify resource/Region support for cold storage and cross-region copy. Vault Lock can enforce retention. S3 versioning and Object Lock mitigate deletion risks; replication alone can propagate unwanted changes depending on configuration. DynamoDB PITR and Aurora snapshots support recovery to new resources; measure restoration time.

Architect stateless compute across AZs, use health checks, queues, retry with exponential backoff and jitter, circuit breakers, timeouts and idempotency. CloudFormation or infrastructure-as-code makes reconstruction repeatable. Route 53 failover and Global Accelerator can redirect traffic, but data readiness, DNS caching, application dependencies and failback matter.

References: [Reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html), [AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html).
