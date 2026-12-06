# Integration and event-driven design

| Service | Role |
|---|---|
| SQS | Durable queue, independent consumer pacing |
| SNS | Publish/subscribe fan-out |
| EventBridge | Rule-based event routing and scheduling (Scheduler) |
| Step Functions | Stateful workflow orchestration |
| Amazon MQ | Managed ActiveMQ/RabbitMQ compatibility |
| API Gateway | Managed API front door |
| SES | Transactional email |

Standard SQS offers at-least-once delivery and best-effort ordering. FIFO preserves order within message groups and supports deduplication within its deduplication interval; it does not guarantee exactly-once business side effects. Use idempotency keys and conditional writes. Visibility timeout hides an in-flight message; extend it for long processing. Configure DLQs and redrive policies; a DLQ can affect strict ordering. Lambda polls SQS via event-source mappings and deletes successful messages; use partial batch responses for independent failures. AWS recommends a visibility timeout at least six times the Lambda function timeout plus the batching window for SQS integrations.

SNS fan-out to separate SQS queues gives each consumer independent buffering; subscription filtering limits irrelevant events. EventBridge routes events by pattern; configure retries and DLQs where supported. Step Functions handles branching, retries and workflow state. S3 notifications can target supported queues, topics, Lambda or EventBridge; use distinct prefixes/buckets to prevent recursive triggers.

API Gateway supports REST/HTTP/WebSocket APIs with different features. Use IAM, authorizers or supported identity mechanisms; API keys and usage plans are not authorization. Choose throttling, request validation and WAF where supported. Buffer burst writes with queues and constrain downstream concurrency.

References: [SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html), [Lambda SQS](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html), [EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html).
