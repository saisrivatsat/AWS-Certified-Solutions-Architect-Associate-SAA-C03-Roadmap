# Identity, security and governance

## Identity and authorization
IAM users are long-lived identities; roles provide temporary STS credentials. Prefer IAM Identity Center for workforce access and roles for workloads. EC2 instance profiles expose role credentials; Lambda execution roles authorize outgoing calls; ECS task roles authorize application calls (task execution roles serve the container agent); EKS Pod Identity or IRSA scopes permissions to workloads. Cross-account access requires a trust policy and appropriate identity permissions; third-party access should use an external ID where appropriate.

Policy evaluation: explicit deny wins. SCPs set maximum permissions for member accounts, not grants. Permission boundaries constrain identity permissions. Resource policies authorize access to resources; conditions such as aws:PrincipalOrgID, aws:SourceVpce and aws:SecureTransport narrow access. Test restrictive S3 policies carefully to avoid lockout. Enable root MFA, avoid root access keys, and follow current organization root-access guidance.

## Encryption and credentials
| Service | Purpose |
|---|---|
| KMS | Managed cryptographic keys, policy-controlled use, envelope encryption and CloudTrail auditing |
| Secrets Manager | Secrets and supported automatic credential rotation |
| Systems Manager Parameter Store | Configuration and SecureString parameters; use KMS permissions for decryption |
| ACM | TLS certificates for supported endpoints; imported certificates require external renewal |
| CloudHSM | Dedicated HSMs with customer-controlled key operations |

Use TLS on each relevant connection, not merely the client-to-load-balancer hop. SSE-S3 and SSE-KMS encrypt S3 data at rest; client-side encryption protects data before upload. Changing a bucket's default encryption does not rewrite existing objects; use inventory and supported batch copy operations if needed. KMS rotation changes key material, not the ciphertext already stored. Encrypted snapshot sharing requires a shareable customer-managed key and appropriate cross-account permissions.

## Threat protection
- WAF: HTTP-layer rules (SQL injection, XSS, rate limiting, geographic filtering). Shield: DDoS protection; Advanced adds additional protections and support for eligible resources.
- Network Firewall: managed VPC network inspection. Gateway Load Balancer: scale and route through virtual network appliances.
- GuardDuty: threat detection; Inspector: workload vulnerability findings; Macie: sensitive data discovery in S3; Security Hub: aggregate security findings.
- CloudTrail records API activity; Config records resource configurations and evaluates rules. Neither replaces preventive controls.
- Organizations and Control Tower help enforce account and regional guardrails. Test region-deny policies for global-service exceptions.

## Decision exercise
Design a vendor data ingestion account that cannot use long-lived credentials. Sketch trust and permissions, bucket conditions, KMS policy, and audit logs. Explain which controls prevent access versus detect misuse.

References: [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html), [KMS](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html), [Security](https://aws.amazon.com/security/).
