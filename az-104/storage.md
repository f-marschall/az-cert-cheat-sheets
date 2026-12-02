# Azure Storage

## Account and access

- General-purpose v2 supports Blob, Files, Queue and Table.
- Hierarchical namespace enables ADLS Gen2 capabilities.
- Use Entra RBAC for data access, account keys for broad shared-key access, and SAS for scoped delegated access.
- User delegation SAS is supported for Blob Storage and signed using Entra-derived credentials; service SAS targets a service resource; account SAS can cover multiple services.
- Stored access policies apply to service SAS on supported resources, not account or user delegation SAS.

| Redundancy | Primary region | Secondary region |
|---|---|---|
| LRS | Three local copies | None |
| ZRS | Three availability zones | None |
| GRS | LRS | Asynchronous LRS |
| GZRS | ZRS | Asynchronous LRS |
| RA-GRS / RA-GZRS | As above | Read access before failover |

- Geo-replication is asynchronous: failover can lose recent writes.
- Region and account support vary.

## Blob lifecycle and protection

- Hot, Cool, Cold and Archive have different access costs and minimum retention periods (typically 30, 90 and 180 days for Cool, Cold and Archive on GPv2).
- Archive is offline; rehydrate before reading.
- Lifecycle rules can transition/delete eligible blobs, versions and snapshots.
- Soft delete retains deleted data for a configured period.
- Versioning preserves prior versions on writes; container soft delete restores containers.
- Immutable storage supports retention policies and legal holds.

- Azure Files supports SMB/NFS depending on account/configuration; Azure File Sync caches SMB shares on Windows Server.

## Example

- A workload needs zone resilience and readable geo-replicated data: select RA-GZRS where supported.
- For a partner uploading one blob, grant narrowly scoped short-lived SAS rather than an account key.

```bash
az storage blob list --account-name <account> --container-name <container> --auth-mode login
```

- **Exam traps:** Management Reader is not Blob Data Reader.
- Private Endpoint does not disable public access.
- Archive cannot be read immediately.


## Figure

```mermaid
flowchart LR
  B[Blob hot] --> C[Cool]
  C --> D[Cold]
  D --> A[Archive]
  A --> R[Rehydrate to online tier]
  B --> V[Previous versions]
  V --> L[Lifecycle cleanup]
```

## Reference

https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy
