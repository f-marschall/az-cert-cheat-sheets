# Files, objects, integration, and analytics

## Unstructured storage decisions

| Requirement | Evaluate | Reject when |
|---|---|---|
| HTTP-accessed media and documents | Blob Storage | Application requires ordinary shared filesystem semantics |
| Managed SMB/NFS shares | Azure Files with supported protocol/tier | Measured latency/throughput or protocol features are unsupported |
| Demanding enterprise file workloads | Azure NetApp Files | Cost, region, or workload does not justify it |
| Hierarchical analytics namespace | Data Lake Storage Gen2 | Hierarchy adds no value or conflicts with required features |
| Local Windows file cache with cloud share | Azure File Sync | Application expects synchronization to replace backups |

Size for capacity, IOPS, throughput, file count, and latency independently. A large enough share is not necessarily fast enough. Separate archive retrieval time from transfer time: offline object storage cannot meet immediate-read requirements.

[Reference: choosing data models](https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/understand-data-store-models)

## Integration runtime and pipeline design

| Component / decision | Purpose |
|---|---|
| Linked service | Connection/authentication configuration |
| Dataset | Describes the data used by an activity |
| Activity | A movement, transformation, or control step |
| Pipeline and trigger | Orchestrates steps and schedules/events |
| Azure integration runtime | Managed execution/connectivity for supported activities |
| Self-hosted integration runtime | Reaches supported private/on-premises sources from a managed host |

Choose ETL versus ELT based on where transformation should run. For a daily on-premises SQL extract, design connectivity, credentials, incremental watermarks, and repeatable loads. A self-hosted runtime needs availability and maintenance; it is not an automatic bypass of firewalls.

Avoid moving the complete source repeatedly when an incremental feed can meet the objective. Define how late, duplicate, or malformed records are handled.

[Reference: Data Factory concepts](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities)

## Analysis selection

| Question | Candidate |
|---|---|
| Large SQL warehouse queries | Dedicated analytical warehouse such as Synapse dedicated SQL pool |
| Query lake files without provisioning a dedicated SQL warehouse | Synapse serverless SQL where supported |
| Spark transformation, notebooks, and data engineering | Databricks or suitable Spark platform |
| Continuous time-window calculations over events | Stream Analytics |
| Integrated lake, warehouse, engineering, and BI platform | Evaluate Microsoft Fabric and organizational platform constraints |

- OLTP databases serve operational transactions; OLAP systems optimize analytical access. Choose the appropriate serving layer.
- An ingestion service such as Event Hubs buffers streams; a processing service performs aggregations and transformations.
- Consider freshness requirements: nightly ETL cannot provide a five-second operational dashboard.
- Preserve replayable raw inputs when correcting processing logic is a requirement.

## Worked scenario

Factories produce telemetry continuously, while finance needs nightly historical analysis. Ingest streams into Event Hubs, process time windows with a suitable stream engine, and retain raw data in a lake for batch analysis. Use a separate analytical serving model for finance rather than expecting the event broker to perform warehouse joins.

## References

- [Synapse overview](https://learn.microsoft.com/en-us/azure/synapse-analytics/overview-what-is)
- [Stream Analytics overview](https://learn.microsoft.com/en-us/azure/stream-analytics/stream-analytics-introduction)
