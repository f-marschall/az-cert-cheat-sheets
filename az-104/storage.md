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

## Redundancy decision matrix

| Requirement | Choice |
|---|---|
| Lowest cost, local hardware protection | LRS |
| Availability zone resilience | ZRS |
| Secondary region replication | GRS |
| Zone and region resilience | GZRS |
| Read from secondary before failover | RA-GRS / RA-GZRS |

```mermaid
flowchart LR
  subgraph Primary region
    A[Zone 1] --- B[Zone 2] --- C[Zone 3]
  end
  subgraph Secondary region
    D[Local replica 1] --- E[Local replica 2] --- F[Local replica 3]
  end
  C -->|Asynchronous geo replication| D
```

- Figure illustrates GZRS; RA-GZRS additionally permits supported reads from secondary endpoint.
- GRS/GZRS are not backups against all logical deletion scenarios.
- Object replication is separate asynchronous blob replication between configured storage accounts; requires supported block blobs, change feed and versioning prerequisites.
- Review last sync time before customer-managed failover; recent writes can be lost.

## SAS comparison

| SAS | Signing | Scope |
|---|---|---|
| User delegation | Entra-derived user delegation key | Blob/ADLS supported resources |
| Service | Account key | Specific service resource |
| Account | Account key | Selected services/resource types |

- Set least privilege permissions, short expiry and HTTPS-only when appropriate.
- Stored access policies enable centralized control/revocation for associated service SAS tokens.
- Rotating account keys can invalidate SAS tokens signed with the rotated key.
- Disable Shared Key access when supported and required; user delegation SAS remains an option for Blob.
- Storage network restrictions and authorization both need to allow a request.

## Access tiers

| Tier | Access | Minimum retention for typical GPv2 pricing |
|---|---|---|
| Hot | Frequent, online | None |
| Cool | Infrequent, online | 30 days |
| Cold | Rare, online | 90 days |
| Archive | Offline, rehydrate first | 180 days |

- Early deletion charges may apply before minimum retention ends.
- Archive availability depends on redundancy and account configuration.
- Lifecycle policies can transition eligible objects based on age and delete old versions.
- Lifecycle management does not rehydrate archived blobs.

## Data protection selection

| Feature | Use |
|---|---|
| Blob soft delete | Recover deleted blobs within retention |
| Versioning | Preserve prior blob versions |
| Container soft delete | Recover deleted containers |
| Snapshot | Point-in-time read-only copy |
| Immutability | WORM retention / legal hold |

- Use Azure Files share snapshots and soft delete as appropriate; blob protection features are not interchangeable with file share protection.
- Azure Files SMB identity-based access requires both appropriate share-level permission and file/directory ACLs.
- Storage encryption at rest is enabled by default; customer-managed keys require compatible key management and permissions.

## Data transfer example

```bash
azcopy login
azcopy copy './data' 'https://<account>.blob.core.windows.net/<container>' --recursive
```

## Reference

https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy
