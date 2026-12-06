# Cost optimization

Choose pricing based on observed usage, not just advertised discounts. On-Demand has no long commitment; Savings Plans commit to hourly spend; EC2 Reserved Instances provide billing discounts with specific terms; zonal capacity reservations reserve capacity and are distinct from discounts. Spot uses spare capacity and may be interrupted. Use diversified capacity pools and a reliable baseline for critical services.

Compute Savings Plans cover eligible EC2, Fargate and Lambda usage. Rightsize with metrics and Compute Optimizer; scale out/in with demand; schedule nonproduction workloads. Stopping an EC2 instance can leave EBS and other charges. RDS stop/start support varies and stopped instances can restart automatically after seven days; consider snapshots and restore for long idle intervals if RTO permits.

Storage: choose lifecycle policies by retention and retrieval patterns; account for request, transition, minimum duration, monitoring and retrieval fees. Clean up orphan snapshots and noncurrent versions where retention permits. Network: compare NAT processing, endpoint costs, cross-AZ and regional transfer; use S3/DynamoDB gateway endpoints where appropriate. CDN caching and colocating analytics with data may reduce transfer and origin load.

Cost Explorer analyzes historic costs; Budgets alert on thresholds (not instant hard caps); Cost and Usage Reports/Data Exports support granular analysis; allocation tags and Cost Categories help attribution. Cost Anomaly Detection highlights unexpected spend. Use the AWS Pricing Calculator before deployment.

References: [Cost management](https://aws.amazon.com/aws-cost-management/), [Pricing Calculator](https://calculator.aws/), [Cost optimization pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html).
