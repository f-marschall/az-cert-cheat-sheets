# Design data storage and integration

## Detailed notes

- [Relational databases: compatibility, tiers, scale, and protection](data/01-relational.md)
- [Cosmos DB: partition keys, consistency, throughput, and availability](data/02-cosmos-db.md)
- [Files, objects, integration, and analytics decisions](data/03-files-integration-analytics.md)

## Choose the data model first

| Access pattern | Candidate |
|---|---|
| Relational transactions and joins | Azure SQL or managed PostgreSQL/MySQL |
| Document-oriented application with partitioned access | Azure Cosmos DB |
| Simple key/value entities | Azure Table Storage |
| Objects, images, backups, and large files | Blob Storage |
| Shared SMB/NFS file access | Azure Files; evaluate Azure NetApp Files for demanding workloads |
| Hierarchical data lake for analytics | Data Lake Storage Gen2 |

Start with query patterns, consistency, latency, growth, and residency. A flexible schema alone is not enough reason to select a globally distributed database.

[Reference: data models](https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/understand-data-store-models)

## Relational service and tier selection

| Requirement | Candidate |
|---|---|
| Managed individual SQL databases | Azure SQL Database |
| Multiple databases with varying demand sharing resources | SQL Database elastic pool |
| Broad SQL Server instance compatibility with managed operations | Azure SQL Managed Instance |
| OS access or SQL Server features requiring full control | SQL Server on Azure VMs |

- Verify feature compatibility before choosing a migration target; Managed Instance is not identical to SQL Server on a VM.
- Compare General Purpose, Business Critical, and Hyperscale where supported by the chosen product.
- Provisioned compute suits predictable demand; serverless can suit intermittent workloads where its scaling and pause behavior fit.
- Read replicas scale eligible reads, not all writes. Sharding changes the application and data model.
- Separate availability from protection: backups address historical recovery; replicas support continuity.

[Reference: Azure SQL options](https://learn.microsoft.com/en-us/azure/azure-sql/azure-sql-iaas-vs-paas-what-is-overview)

## Durability and object lifecycle

| Option | Protection pattern |
|---|---|
| LRS | Local copies within one datacenter |
| ZRS | Copies across availability zones in a region |
| GRS | Local primary copies plus asynchronous secondary-region replication |
| GZRS | Zone-redundant primary plus asynchronous secondary-region replication |
| RA-GRS / RA-GZRS | Adds secondary read access |

- Geo-replication can lose recent writes during failover. Secondary read access does not make the secondary writable.
- Match hot, cool, cold, or archive storage to access frequency, retrieval needs, and supported account features.
- Use versioning, soft delete, or immutability for the appropriate deletion and retention requirements.
- **Exam trap:** Replication can replicate unwanted changes; it is not a historical backup.

[Reference: Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)

## Integration and analysis

| Requirement | Candidate |
|---|---|
| Scheduled movement and orchestration across data stores | Azure Data Factory pipelines |
| Access on-premises data from supported ADF activities | Self-hosted integration runtime |
| Spark-based transformation and lake processing | Azure Databricks |
| Enterprise analytical warehouse and SQL/Spark analysis | Evaluate Azure Synapse Analytics or Microsoft Fabric |
| Continuous stream processing | Azure Stream Analytics or a suitable streaming engine |

Choose ETL when transformation precedes loading; ELT when the destination performs transformation after loading. Include credentials, private connectivity, retries, and data quality in the design. Microsoft's current Data Factory guidance also points new integration projects toward Fabric Data Factory; match the question's platform requirements.

## Worked scenario

An order system needs transactions and joins, while product images need cheap object storage. Use a relational database for orders and Blob Storage for images. Move analytical copies through a pipeline rather than running every large report against the transaction database.

[Reference: Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/introduction)
