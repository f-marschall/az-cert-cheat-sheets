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

## Storage account provisioning and network access

1. Select the account kind/performance tier for the required services; premium account types have specialized capabilities.
2. Select supported region and redundancy, then configure secure transfer and minimum TLS.
3. Decide public endpoint access versus Private Endpoints for each required subresource.
4. Configure data authorization separately from network access.
5. Add protection, lifecycle rules, diagnostic settings, and cost monitoring.

For Blob/ADLS/Queue/Table public endpoints, selected-network rules can allow subnets, public IP ranges, or supported resource instances. A subnet rule needs the appropriate service endpoint. Trusted-service exceptions are specific exceptions, not permission for every service hosted in Azure. Private Endpoint traffic uses a separate private access path.

**Scenario:** A SAS works from a laptop but fails from a build agent after selected-network rules are enabled. Check the agent's network source and endpoint path: SAS does not bypass the firewall.

[Reference: storage firewall rules](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security)

## Azure Files identity and recovery

- For SMB, choose a supported identity source: AD DS, Microsoft Entra Domain Services, or supported Microsoft Entra Kerberos configuration. Prerequisites differ by identity source and client.
- Effective access combines share-level permission with file/directory permissions. A share-level Contributor role does not automatically override an NTFS deny.
- Confirm the client can reach SMB TCP 445 or a supported alternative access path, and resolve the correct storage hostname.
- A share snapshot preserves a point-in-time state; it is not a writable independent share.
- Share soft delete protects deletion of the share. It does not recover every individually deleted file from an active share.
- Azure File Sync uses a Storage Sync Service, sync group, cloud endpoint, and server endpoints. Cloud tiering can replace local file content with a recallable placeholder.
- Azure File Sync is synchronization, not protection against every unwanted deletion.

**Scenario:** A user can mount a share but cannot open one folder. Inspect file/directory ACLs after confirming share-level permission. Replacing the storage account key is not the first identity fix.

[Reference: Azure Files identity-based access](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-active-directory-overview)

## Object replication setup

- Use supported block blobs/accounts; enable source change feed and blob versioning on source and destination.
- Configure source/destination container mappings and any prefix/time filters.
- Replication is asynchronous; inspect replication status instead of assuming immediate copying.
- Review unsupported configurations such as hierarchical namespace and archive-related restrictions in the current support matrix.
- Object replication is a policy between accounts; GRS/GZRS is account redundancy managed by the storage service.

[Reference: object replication](https://learn.microsoft.com/en-us/azure/storage/blobs/object-replication-overview)

## Keys, tools, and copy operations

- Storage accounts expose two account keys so clients can transition to one while the other is rotated. Inventory dependent applications/SAS before rotation.
- Stored access policies support revoking associated service SAS without rotating the whole account key; they do not apply to account SAS or user delegation SAS.
- Storage Explorer is a graphical tool for navigating supported storage resources with Entra, SAS, or other supported connection methods. Its network path must still be permitted.
- AzCopy `copy` transfers data; `sync` compares source and destination. Deletion behavior must be explicitly understood before using sync for a live destination.
- For cross-account copies, establish the required access to both endpoints. Authentication to the source alone is insufficient.

```bash
# Study example: uploads a local directory with Entra authentication.
azcopy login
azcopy copy './reports' 'https://<account>.blob.core.windows.net/<container>' \
  --recursive=true
# Inspect account keys without printing secret values.
az storage account keys list -g <resource-group> -n <account> \
  --query '[].keyName' -o table
```

**Practice:** Explain how you would recover an overwritten block blob, an entire deleted container, and an individual Azure Files document. Select a different appropriate recovery mechanism for each and state which feature had to be enabled beforehand.

## Reference

https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy
