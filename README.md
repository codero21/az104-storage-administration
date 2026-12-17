# Azure Storage Administration | AZ-104 Hands-on Project

**Author:** Rollin Francois  
**Environment:** Personal Azure sandbox  
**Completed:** December 2026  
**Services:** Azure StorageV2, Blob Storage, Microsoft Entra ID, Azure RBAC, Shared Access Signatures (SAS), Azure Storage firewall

## Project overview
Deployed a secured Azure StorageV2 account and tested identity-based access, short-lived delegated blob access, and network restrictions. This is a hands-on training project, not a production deployment.

## Architecture
![Azure storage architecture](architecture/azure-storage-architecture.png)

The storage account contains a private blob container and test PNG. Microsoft Entra ID authenticates the administrator; the **Storage Blob Data Contributor** role authorizes blob operations. A SAS URL grants scoped temporary read access. Storage firewall rules restrict network access independently of RBAC.

## Configuration
| Item | Configuration |
|---|---|
| Resource group | `rg-az104-storage-lab` |
| Storage account | `staz104rollin01` (StorageV2, East US) |
| Performance / redundancy | Standard / LRS |
| Blob access tier | Hot |
| Container | `az104-lab-data` (private) |
| Test object | `az104-test.png` (block blob) |
| Encryption | Microsoft-managed keys; secure transfer required; TLS 1.2 |
| Data protection | 7-day soft delete for blobs, containers, and Azure Files |
| Authentication | Microsoft Entra ID, Storage Blob Data Contributor |
| SAS | Read-only, HTTPS-only, short-lived account-key-signed SAS |
| Network access | Selected networks; one client public IPv4 allow rule (address omitted) |

## Implementation and validation
1. Created a dedicated resource group and StorageV2 account with LRS, Hot access tier, secure transfer, and soft delete.
2. Created a private blob container and uploaded a PNG using Microsoft Entra authentication.
3. Diagnosed an HTTP 403 data-access failure: subscription Owner rights did not provide blob data-plane access. Assigned **Storage Blob Data Contributor** and verified listing/upload worked.
4. Generated a read-only, HTTPS-only SAS URL for the PNG and tested it with an external recipient:
   - **Before start:** denied.
   - **During validity:** image opened.
   - **After expiration:** denied. **3/3 tests passed.**
5. Restricted storage public access to selected networks without an IP allow rule. Blob access failed with HTTP 403 despite valid RBAC.
6. Added the testing client's public IPv4 to the firewall allowlist and confirmed blob listing was restored.

## Lessons learned
- Management-plane Azure Owner permissions and blob data-plane RBAC permissions are different.
- Storage network rules and identity permissions must both permit the request.
- SAS URLs are bearer credentials; expiry and permission scope matter.
- Public endpoint reachability does not imply anonymous blob access.

## Evidence and documentation
- [Portfolio case study (Word)](docs/AZ104-Storage-Case-Study.docx)
- [Architecture PNG](architecture/azure-storage-architecture.png)

## Security and cost notes
- No storage keys, connection strings, SAS tokens, full SAS URLs, or client public IPs are included.
- The diagram uses an Azure identity icon to illustrate authentication, not a deployed Entra resource inside the resource group.
- For a reusable lab, verify current Azure pricing and remove resources when no longer needed.

## Resource cleanup

**Completed December 2026:** After successful validation and publication of the project evidence, I deleted the dedicated Azure lab resource group (`rg-az104-storage-lab`) and its contained storage resources to prevent ongoing sandbox charges.

The architecture diagram and test results remain in this repository as documentation of the completed deployment. The live Azure endpoints are no longer available.

## Further reading
- [Create an Azure storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create)
- [Manage storage account keys](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage)
- [Authorize access to blobs using Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory)
