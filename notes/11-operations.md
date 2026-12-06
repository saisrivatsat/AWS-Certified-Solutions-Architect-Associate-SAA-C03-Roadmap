# Operations and observability

CloudWatch collects metrics, logs and alarms; custom metrics can capture application signals. Use composite alarms to combine conditions and reduce noise; define missing-data behavior. CloudWatch Logs subscriptions deliver logs to supported destinations such as Firehose, Kinesis or Lambda. CloudTrail records account activity and API events; configure appropriate management and data events. AWS Config evaluates resource configurations and compliance; remediation requires additional configuration. VPC Flow Logs capture network-flow metadata.

Systems Manager Session Manager provides managed node access without inbound SSH/RDP ports when prerequisites are met. Run Command executes administrative tasks across managed nodes; Patch Manager automates supported patching; Automation orchestrates runbooks. Use IAM, agent connectivity, logging and least privilege.

CloudFormation models infrastructure as code; change sets preview changes, stack policies protect resources, drift detection identifies supported out-of-band changes. AWS Organizations groups accounts; Control Tower provides landing-zone governance. Resource Groups and Tag Editor help discover tagged resources; required-tag rules detect missing tags. EventBridge can respond to CloudTrail events and operational findings. ACM expiration events support renewal alerts for imported certificates.

Operational readiness: establish SLOs, dashboards, incident response, runbooks, deployment rollback, backup restore tests and cost alarms. Never store credentials or employer data in public repositories.

References: [CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html), [Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html).
