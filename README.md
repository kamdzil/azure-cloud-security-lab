# Azure Cloud Security Lab

### Identity, access control, secure storage, and security investigations

I built this lab in Microsoft Azure to practice assigning permissions, securing a storage account, testing access, and investigating changes through Azure Activity Logs. The project follows the evidence from initial configuration through an access-denied error, a scoped role assignment, a successful file upload, and a blocked anonymous request.

**Author:** Kamil Aitcheikh  
**Platform:** Azure for Students, Azure portal, macOS  
**Lab evidence captured:** November 17, 2026

## Results at a glance

| Area | What I implemented or investigated | Evidence |
| --- | --- | --- |
| Identity and RBAC | Created a managed identity and assigned Reader at the lab resource-group scope. | [04](azureprojss/04-managed-identity-overview.png), [05](azureprojss/05-rbac-reader-role-assignment.png) |
| Storage security | Restricted network access to selected networks/IP addresses; required secure transfer and TLS 1.2; disabled anonymous blob access and account-key authorization. | [06](azureprojss/06-storage-network-restrictions.png), [08](azureprojss/08-storage-security-settings.png), [12](azureprojss/12-storage-account-overview.png) |
| Data protection | Configured Microsoft-managed encryption and seven-day soft delete for blobs and containers. | [07](azureprojss/07-storage-data-protection.png), [09](azureprojss/09-storage-encryption.png) |
| Data access | Investigated denied access through Microsoft Entra ID, assigned Storage Blob Data Contributor at the container scope, and uploaded a test file. | [14](azureprojss/14-blob-access-denied-before-rbac.png), [15](azureprojss/15-blob-data-contributor-rbac.png), [16](azureprojss/16-blob-upload-success.png) |
| Anonymous access | Tested the blob URL without a signed access token and observed `PublicAccessNotPermitted`. | [17](azureprojss/17-anonymous-blob-access-denied.png) |
| Security investigations | Reviewed a role-assignment event, diagnosed an Azure regional deployment restriction, and traced a resource-group tag change. | [19](azureprojss/19-rbac-activity-investigation.png), [20](azureprojss/20-azure-policy-denial-investigation.png), [21](azureprojss/21-azure-policy-json-investigation.png), [23](azureprojss/23-configuration-change-investigation.png) |
| Cost review | Recorded the portal showing $0.00 November costs and $100 of available student credit at the time of capture. | [25](azureprojss/25-azure-cost-verification.png) |

## Environment and access boundaries

| Component | Configuration |
| --- | --- |
| Resource group | `RG-CloudSecurity-Lab` |
| Managed identity | `mi-cloudsecurity-reader`, deployed in Canada Central |
| Managed-identity role | Reader, scoped to the resource group |
| Storage account | Standard StorageV2, locally redundant storage, Canada Central |
| Blob container | `security-evidence`, private anonymous-access level |
| Test file | `azure-security-test.txt` |
| User data-access role | Storage Blob Data Contributor, scoped to the container |
| Resource-group tag | `Environment = SecurityLab` |

The managed identity and my interactive user account served different purposes. The identity demonstrates a scoped Reader assignment. My user account retained its inherited Owner role for lab administration and received a separate container-scoped data role for the upload exercise. The screenshots show the role configuration; they do not represent a workload authenticating as the managed identity.

## Selected evidence

### Reader assigned at the resource-group scope

![Managed identity with the Reader role at the lab resource group](azureprojss/05-rbac-reader-role-assignment.png)

### Deployed storage account settings

![Storage account overview showing configured security and network settings](azureprojss/12-storage-account-overview.png)

### Anonymous blob access blocked

![Unsigned blob request returning PublicAccessNotPermitted](azureprojss/17-anonymous-blob-access-denied.png)

## Project documentation

- **[Lab build and validation](docs/01-lab-build.md):** Setup, permissions, storage configuration, access testing, and the cost snapshot.
- **[Security investigations](docs/02-security-investigations.md):** Evidence, reasoning, and conclusions for the RBAC change, deployment denial, and configuration change.
- **[Screenshot folder](azureprojss/):** All 25 numbered images, with account identifiers and other selected details redacted.

## What I learned

- Resource-management permissions and permissions to access blob contents are separate. The denied request and later successful upload made that distinction visible in the lab.
- Role scope matters. I assigned the data-access role to the container used for the exercise rather than to the entire subscription.
- Network restrictions, identity authorization, and anonymous-access settings address different parts of the access path.
- The detailed JSON error can explain a deployment failure more clearly than the summary message.
- An investigation is stronger when the conclusion is tied to a specific operation, actor, resource, timestamp, and result.

Microsoft documents the separate role requirements for [blob data access through Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access).

## Scope

This was a controlled learning lab. The storage account used a public endpoint restricted to selected networks/IP addresses; the overview shows no private endpoint connections. The investigations used administrative Activity Log events and direct access tests. The documented regional restriction was imposed by Azure and investigated during deployment.

The cost figure is the value displayed when screenshot 25 was captured, rather than a statement about subsequent usage. Soft delete was configured; a deletion-and-restore exercise is not included in the evidence.

## Technologies and skills

**Microsoft Azure · Microsoft Entra ID · Azure RBAC · Managed identities · Azure Blob Storage · Storage network restrictions · TLS · Encryption · Soft delete · Azure Activity Log · JSON analysis · Cloud security documentation**

