# Databases and caching

| Service | Best fit |
|---|---|
| RDS | Managed relational engines and SQL transactions |
| Aurora | MySQL/PostgreSQL-compatible managed relational clusters |
| DynamoDB | Key-value/document access with predictable low latency |
| ElastiCache | In-memory cache or shared sessions |
| Redshift | Analytical columnar warehouse |
| Neptune | Graph relationships |
| DocumentDB | MongoDB-compatible document workloads; verify feature compatibility |

RDS Multi-AZ DB instance deployments use a synchronous standby for availability, not read scaling. Multi-AZ DB clusters have readable standby instances. Read replicas usually use asynchronous replication; account for lag, routing and promotion. Aurora readers can scale read capacity; Aurora Serverless v2 adjusts compute within configured limits. Aurora Global Database replicates across Regions for disaster recovery and global reads; evaluate replication lag and failover. Aurora cloning uses copy-on-write for fast test copies.

RDS Proxy pools connections and improves connection management and failover behavior, not query execution speed by itself. Slow reads may require indexes, query tuning, read replicas or caching. Storage autoscaling addresses capacity, not necessarily IOPS. Encrypt an existing unencrypted RDS instance through an encrypted snapshot copy and restore, planning cutover.

DynamoDB: choose partition keys to spread load, use sort keys for range queries, GSIs for alternate access patterns, on-demand for variable demand or provisioned capacity for predictable workloads. Conditional writes support idempotency; TTL expiration is asynchronous. Global tables replicate across Regions; PITR restores to a new table and recovery time must be tested. DAX caches supported read patterns; application integration is required. ElastiCache improves hot reads and shared sessions, with invalidation and failover design.

References: [RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html), [Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html), [DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html).
