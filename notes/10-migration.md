# Migration and hybrid architectures

| Service | Use |
|---|---|
| DataSync | Managed online file/object data transfer with scheduling and bandwidth controls |
| Transfer Family | Managed SFTP/FTPS/FTP and supported transfer workflows |
| Storage Gateway | Hybrid file, volume or tape access; local caching depending on gateway type |
| DMS | Database full load and change data capture |
| Application Migration Service | Server rehosting with replication |
| Direct Connect / VPN | Hybrid network connectivity |

Estimate transfer time as bytes × 8 / effective bits per second, allowing overhead and shared bandwidth. DataSync can preserve supported metadata and verify transfers; validate destination protocol and network paths. Offline transfer options have changing availability: check current AWS Snow Family eligibility and alternatives before selecting them. Do not assume older services are available to new customers.

For DMS, assess engine versions, schema compatibility, LOBs, replication lag, source logging, target permissions and cutover. Schema conversion is needed where incompatible; homogeneous migrations may not need it. Test counts, checksums and business-level reconciliation, and retain a rollback strategy.

Migration patterns include rehost, replatform, refactor, repurchase, relocate, retain and retire. Choose based on business objectives and technical constraints. Hybrid Windows access requires supported SMB/AD configuration; S3 File Gateway presents object-backed file shares and is not a general-purpose replacement for every POSIX workload.

References: [DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html), [DMS](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html), [Storage Gateway](https://docs.aws.amazon.com/storagegateway/latest/userguide/WhatIsStorageGateway.html), [Migration](https://aws.amazon.com/cloud-migration/).
