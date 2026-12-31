# AWS Certified Solutions Architect – Associate (SAA-C03) Roadmap

A structured learning portfolio for AWS architecture, maintained by Sai Srivatsa Thangallapelly. I am using this repository to consolidate cloud architecture concepts, topic-wise notes, service comparisons and practical exercises into a reusable study roadmap.

## Start here

The roadmap draws on publicly available AWS documentation, the official exam guide, AWS Skill Builder and educational video resources. The references below are suggested learning resources; the repository does not claim that every course has been completed.

| Official exam domain | Weight | Study modules |
|---|---:|---|
| Secure architectures | 30% | [Identity and security](notes/01-security.md), [Networking](notes/04-networking.md) |
| Resilient architectures | 26% | [Compute](notes/03-compute.md), [Integration](notes/06-integration.md), [Recovery](notes/08-resilience.md) |
| High-performing architectures | 24% | [Storage](notes/02-storage.md), [Databases](notes/05-databases.md), [Analytics](notes/07-analytics.md) |
| Cost-optimized architectures | 20% | [Cost](notes/09-cost.md), [Migration](notes/10-migration.md), [Operations](notes/11-operations.md) |

Also explore [AI services](notes/12-ai.md), [Architecture patterns](architecture/README.md), [Hands-on labs](labs/README.md), [Service comparisons](revision/README.md), and the [coverage checklist](roadmap.md).

## Recommended resources

- [Official SAA-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03.html)
- [Official in-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-in-scope-services.html)
- [AWS certification preparation and official practice resources](https://aws.amazon.com/certification/certification-prep/)
- [AWS Skill Builder](https://skillbuilder.aws/)
- [AWS official YouTube channel](https://www.youtube.com/@amazonwebservices)
- [AWS Events YouTube channel](https://www.youtube.com/@AWSEventsChannel)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)

## Study approach

1. Learn the service and its operating model.
2. Compare alternatives using security, availability, performance, cost and operational effort.
3. Draw an architecture and trace failure paths.
4. Complete small labs and clean up resources.
5. Practice with authorized practice materials and explain decisions without memorizing answers.

## Architecture decision practice

After working through a topic, write a short decision record instead of memorizing individual service names. For each scenario, capture:

| Question | What to record |
|---|---|
| Requirement | Workload, traffic pattern, latency, data sensitivity, and recovery objectives |
| Options | At least two feasible architectures |
| Decision | Selected design and why it fits the requirements |
| Trade-offs | Security, reliability, performance, cost, and operational burden |
| Validation | How failure recovery, access controls, and expected performance could be tested |

Example: a static learning site has unpredictable traffic and no server-side application logic. Compare object storage plus a CDN against an always-running web server. Evaluate private access to the origin, TLS, caching, deployment, and operating effort. Explain what would change if the site needed authenticated, user-specific data. Treat this as a design exercise rather than a deployment claim.

## Status and integrity

This is a living study guide, not an official AWS publication. It contains original educational notes, not actual exam questions, exam recollections or answer dumps. Labs are proposed exercises until independently completed. Service features, prices and quotas change; check the linked AWS documentation before deploying. The maintainer earned AWS Certified Solutions Architect – Associate in December 2026. This does not make the guide an official AWS publication or imply that every lab has been completed. Credentials are listed on the [maintainer's LinkedIn profile](https://www.linkedin.com/in/saisrivatsat/details/certifications/).


## Cloud Architect | Exam Studio

An independent browser-based practice simulator: 65 original questions, 130- or 140-minute full mock sessions, quick and topic sets, flagging, end-of-exam review, raw practice scores and explanations. [Explore the simulator source and launch instructions](practice/README.md). No exam dumps or confidential content are included.
