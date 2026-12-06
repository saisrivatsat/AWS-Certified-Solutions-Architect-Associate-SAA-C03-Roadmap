# Service selection quick reference

| Requirement | Consider | Distinction |
|---|---|---|
| Private S3/DynamoDB access from VPC | Gateway endpoint | Avoid NAT for supported traffic |
| Expose one private service across VPCs | PrivateLink | Service-level access rather than network-wide peering |
| HTTP content at global edges | CloudFront | Caching; HTTP-based delivery |
| Global TCP/UDP with static addresses | Global Accelerator | Network acceleration, not content cache |
| Shared Linux files | EFS | NFS rather than block or object |
| Shared Windows files | FSx Windows | SMB and AD |
| Parallel HPC storage | FSx Lustre | High-throughput file access |
| Unknown object access pattern | S3 Intelligent-Tiering | Account for monitoring and optional archive tiers |
| Immutable retained object versions | S3 Object Lock | Compliance mode versus governance |
| Read-heavy relational workload | Read replicas | Offload reads; replication lag |
| Relational failover | Multi-AZ | Availability, not always read scaling |
| Too many database connections | RDS Proxy | Pool connections; not a query cache |
| Shared sessions | ElastiCache | External state |
| Durable job buffer | SQS | Consumers pull independently |
| Independent event subscribers | SNS + SQS | Fan-out and separate buffers |
| Replayable stream | Kinesis or MSK | Retention and consumer offsets |
| SQL over S3 | Athena | Pay for scanned data or configured capacity |
| Managed ETL | Glue | Catalog, transformations and supported bookmarks |
| API audit | CloudTrail | Who called what |
| Resource configuration history | Config | State and compliance evaluation |
| Runtime metrics and alarms | CloudWatch | Performance/operational observability |
| Rotate database credentials | Secrets Manager | Supported automatic rotation |
| Application-layer filtering | WAF | HTTP rules; Shield handles DDoS protection |
| Predictable compute baseline | Savings Plans / RIs | Commitment versus flexibility |
| Interruptible batch capacity | Spot | Design for interruption |

## Self-check prompts (original)
Explain a design decision aloud, including an alternative and why it loses under your assumptions:
1. Compare an S3 gateway endpoint with an interface endpoint for a private workload.
2. Explain how to protect a versioned document from permanent deletion and how to recover it.
3. Design a queue consumer that stays correct when a message is delivered twice.
4. Compare a standby database with a read replica and a connection proxy.
5. Compare a scheduled scaling policy with target tracking.
6. Design a private CDN origin without exposing the bucket.
7. Contrast preventive access policies with detective configuration checks.
8. Explain the cost and recovery tradeoffs of warm standby versus backup and restore.
9. Explain how columnar files and partition pruning affect analytics cost.
10. Explain how to migrate a database while minimizing downtime and verifying correctness.

Use official sample assessments and authorized learning resources for additional practice.
