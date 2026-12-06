# Networking and content delivery

## VPC fundamentals
A VPC defines an IP boundary. Subnets are AZ-specific; route tables decide forwarding. A public subnet routes to an internet gateway; public IPv4 internet access also needs a public address and permissive controls. Private instances can use a public NAT gateway in a public subnet for outbound IPv4; resilient zonal NAT designs use local-AZ routes. IPv6 outbound-only traffic can use an egress-only internet gateway. Security groups are stateful allow lists; network ACLs are stateless allow/deny rules and require return traffic rules.

Gateway endpoints for S3 and DynamoDB route supported VPC traffic without NAT and have no additional endpoint charge. Interface endpoints use private ENIs and AWS PrivateLink, with hourly/data charges. Endpoint policies do not replace IAM or resource policies. VPC peering is nontransitive and requires nonoverlapping CIDRs and routes; Transit Gateway supports hub-and-spoke connectivity. PrivateLink exposes a service rather than broad network connectivity.

## Traffic distribution
| Service | Main role |
|---|---|
| ALB | HTTP/HTTPS, path/host routing, application health checks |
| NLB | TCP/UDP/TLS, static zonal IPs, network-level traffic |
| GWLB | Inline virtual appliances |
| CloudFront | Global HTTP content delivery and caching |
| Global Accelerator | Anycast static IPs, optimized TCP/UDP routing and healthy endpoint selection |
| Route 53 | DNS and health-aware routing |

Route 53 supports simple, weighted, latency, failover, geolocation, geoproximity and multivalue routing. DNS caching affects failover. CloudFront uses cache policies and origin request policies; cache keys must account for necessary variants. Signed URLs/cookies control viewer access; OAC controls private S3 origin access; field-level encryption protects selected sensitive form fields.

Direct Connect supplies dedicated connectivity but is not automatically encrypted. Site-to-Site VPN uses IPsec; choose redundant connections based on availability and encryption requirements. VPC Flow Logs record network-flow metadata, not packet contents or successful application login identity.

References: [VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html), [ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html), [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html), [Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html).
