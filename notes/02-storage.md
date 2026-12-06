# Storage

| Service | Access model | Key tradeoff |
|---|---|---|
| S3 | Object API | Massive scale; not a general POSIX file system |
| EBS | Block device | AZ-scoped; snapshots enable restore; choose IOPS and throughput |
| EFS | NFS shared file system | Regional or One Zone options; Linux shared access |
| FSx for Windows | SMB, Active Directory | Managed Windows file shares; Multi-AZ option |
| FSx for Lustre | High-throughput parallel file system | HPC and S3 integration |
| FSx for ONTAP / OpenZFS | Managed enterprise file systems | Choose protocol, snapshots and migration compatibility |
| Instance store | Local ephemeral block | Data can disappear with instance lifecycle events |

## S3
Standard is general purpose; Standard-IA is for infrequent immediate access; One Zone-IA has reduced AZ resilience. Intelligent-Tiering addresses unknown patterns and has monitoring charges for eligible objects; optional archive tiers introduce restore delays. Glacier Instant Retrieval provides immediate access; Flexible Retrieval and Deep Archive are asynchronous archive classes. Consider minimum duration, object size, transition and retrieval costs.

Versioning preserves previous versions and delete markers. MFA Delete protects permanent version deletion and versioning state changes, not every ordinary delete. Object Lock governance mode allows authorized bypass; compliance mode protects retained versions even against root deletion. Legal holds have no fixed expiration. Lifecycle rules must address noncurrent versions separately; retention controls can prevent lifecycle deletion. Replication requires versioning and suitable IAM/KMS permissions; existing objects may require Batch Replication. Replication is not a substitute for an independent backup.

Multipart upload supports large objects and retries of individual parts. Transfer Acceleration uses edge infrastructure for long-distance uploads; benchmark before paying for it. Presigned URLs grant time-limited operations; block public access by default. CloudFront OAC is preferred for a private S3 REST origin; S3 website endpoints are custom origins and do not support OAC.

## EBS and file systems
gp3 separates baseline capacity and configurable IOPS/throughput; io2 targets demanding I/O; st1/sc1 target suitable sequential workloads and are not boot volumes. Fast snapshot restore avoids lazy initialization in enabled AZs but adds cost. EBS Multi-Attach has limited supported volume types and same-AZ constraints; application coordination is necessary. EFS supports concurrent NFS clients; use mount targets and security groups. FSx Windows supports SMB and AD integration; Lustre is optimized for parallel workloads.

## Exercise
For a research platform, select separate storage for raw objects, concurrent Linux processing, a transactional boot disk and seven-year archives. Explain access latency and failure-domain tradeoffs.

References: [S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [EBS](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html), [EFS](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html), [FSx](https://aws.amazon.com/fsx/).
