# Data engineering and analytics

## Reference architecture
Ingest batch files with DataSync, Transfer Family or application uploads; ingest events with Kinesis Data Streams or Amazon MSK; deliver buffered streams using Amazon Data Firehose; transform with Glue, Lambda or managed Flink; store curated Parquet in S3; query using Athena or Redshift; visualize with QuickSight.

Kinesis Data Streams provides durable ordered records per shard and replay within retention. Choose partition keys and capacity modes; multiple consumers can read independently. Amazon Data Firehose (formerly Kinesis Data Firehose) buffers and delivers to supported destinations; it is not a general replayable event log. Amazon Managed Service for Apache Flink supports stateful stream processing. MSK supports Kafka APIs and consumer groups.

Glue Data Catalog stores metadata; crawlers infer schema; ETL jobs transform data. Job bookmarks track supported previously processed inputs, not universal exactly-once delivery. Partition data by query patterns, avoid excessive small files, and use columnar formats for lower scanned bytes. Athena is serverless SQL over supported data sources; configure workgroups and result encryption. Redshift fits repeated warehouse queries and dimensional workloads. EMR fits managed big-data frameworks and specialized Spark/Hadoop processing. OpenSearch supports search and log analytics.

Lake Formation manages fine-grained permissions for registered data lake resources and supported integrations; it does not automatically grant arbitrary database access. AppFlow provides managed integrations with supported SaaS sources. QuickSight dashboards and dataset permissions govern access; apply row-level security where appropriate.

## Exercise
Design a synthetic sensor-data lake. Explain schema evolution, replay, duplicate handling, sensitive fields, partitions and cost controls.

References: [Glue](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html), [Athena](https://docs.aws.amazon.com/athena/latest/ug/what-is.html), [Kinesis](https://aws.amazon.com/kinesis/), [Lake Formation](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html).
