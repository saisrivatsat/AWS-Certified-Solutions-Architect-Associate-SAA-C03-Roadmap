# Original architecture patterns

## 1. Multi-AZ application
```mermaid
flowchart LR
U[Clients] --> CF[CloudFront and WAF]
CF --> ALB[Public ALB across AZs]
ALB --> A[Private app AZ A]
ALB --> B[Private app AZ B]
A --> DB[(Managed relational database)]
B --> DB
DB -. replication .-> ST[(Standby or reader)]
```
Use separate security groups, TLS, least-privilege roles and database failover. Verify origin restrictions and health checks. Select a standby or readable replica according to the database deployment type.

## 2. Asynchronous processing
```mermaid
flowchart LR
API[API Gateway] --> Q[SQS]
Q --> L[Lambda workers]
L --> D[(DynamoDB)]
Q -. failed deliveries .-> DLQ[Dead-letter queue]
```
Use stable request IDs, conditional writes, bounded concurrency and alarms.

## 3. Data lake
```mermaid
flowchart LR
S[Batch and stream sources] --> R[S3 raw]
R --> G[Glue ETL]
G --> C[S3 curated Parquet]
C --> A[Athena]
A --> BI[QuickSight]
K[IAM KMS Lake Formation] -. controls .-> C
```
Use schema contracts, partitioning, data quality checks and restricted access.

## 4. Private static website
```mermaid
flowchart LR
U[Browser] --> DNS[Route 53]
DNS --> CF[CloudFront HTTPS]
CF -->|OAC signed requests| S[(Private S3 origin)]
```
DNS resolves the distribution; it is not a proxy for HTTP requests. Block public S3 access and configure cache policies and deployment invalidation.

## 5. Regional recovery
Primary application and database replicate or back up to a second Region. Maintain infrastructure templates, test restoration and route traffic after data readiness is confirmed. Document RPO, RTO and failback.
