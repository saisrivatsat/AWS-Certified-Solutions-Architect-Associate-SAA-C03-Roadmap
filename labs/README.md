# Hands-on labs (planned)

Use a personal sandbox account and synthetic data. Review pricing, permissions and Region availability first; budgets are alerts, not hard spending limits. Do not use work credentials or production datasets. Record screenshots only after removing account IDs and sensitive values.

| Lab | Build | Validate | Cleanup |
|---|---|---|---|
| Private S3 | Block public access, versioning, IAM role | Authorized access succeeds; public access denied; recover test object | Delete versions and bucket |
| VPC design | Draw public/private subnets, route tables, endpoints | Trace inbound, outbound and return flows | Delete billable endpoints/NAT if deployed |
| Serverless queue | SQS + Lambda + DynamoDB | Retry a synthetic failure, confirm idempotency and DLQ behavior | Delete mapping, queue, function, table, logs |
| Analytics | S3 synthetic CSV + Glue/Athena | Convert to Parquet; compare scanned bytes and results | Delete jobs, catalogs as appropriate, query results and buckets |
| Monitoring | CloudWatch alarm + SNS | Generate a test metric and confirm notification | Delete alarms, topics and logs |
| Recovery | Snapshot or backup a small test resource | Restore to a new resource and measure recovery | Delete restored resources and permitted backups |
| CDN | Private S3 + CloudFront OAC | Direct S3 access denied; HTTPS works | Disable/delete distribution, remove bucket |

For each lab record: objective, architecture, configuration, validation evidence, limitations, actual cost and cleanup. No lab is marked completed by this guide.
