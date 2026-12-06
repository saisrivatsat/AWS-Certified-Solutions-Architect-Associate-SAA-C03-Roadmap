# Compute and scaling

EC2 provides OS control. Choose general-purpose, compute-, memory-, storage- or accelerated-optimized families according to measured bottlenecks. Launch templates capture configuration; Auto Scaling groups manage capacity and instance replacement. Spread across AZs, configure load balancer health checks, instance warmup and graceful scale-in. Target tracking maintains a metric target; step scaling reacts to alarms; scheduled scaling anticipates known demand; predictive scaling forecasts recurring demand. For workers, use backlog per instance and acceptable processing latency rather than raw queue size alone.

| Platform | When to use |
|---|---|
| EC2 | OS or kernel control, specialized workloads |
| Lambda | Short event-driven execution; manage timeout, concurrency, retries and idempotency |
| ECS on Fargate | Containers without managing hosts |
| EKS | Kubernetes ecosystem and portability requirements |
| Elastic Beanstalk | Managed application environment with conventional deployment workflows |
| AWS Batch | Managed batch scheduling across suitable compute environments |

ECR stores container images. ECS services maintain desired tasks; spread tasks across AZs and use service scaling. Fargate Spot suits interruption-tolerant tasks. Lambda provisioned concurrency addresses cold-start sensitivity; reserved concurrency caps and reserves concurrency. For database-heavy functions, use controlled concurrency and connection pooling. Store shared application state externally.

Blue/green deployments switch traffic between environments; rolling updates replace capacity in stages; canary deployments expose a small fraction first. Design rollbacks, health checks and data-schema compatibility.

References: [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html), [Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html), [Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html), [ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html).
