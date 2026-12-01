# Lab Build and Validation

[Back to the project overview](../README.md) · [Security investigations](02-security-investigations.md)

## Objective

Build a small Azure environment and demonstrate how resource permissions, blob-data permissions, network restrictions, and storage settings affect access. This guide records the configuration and results shown in the lab screenshots.

## 1. Establish the lab environment

I used Azure for Students and checked the available credit before creating resources. The initial resource-group screenshot shows `RG-CloudSecurity-Lab` before the managed identity and storage account were added.

### 01 — Student subscription baseline

The portal displayed $100 of available credit and $0.00 in November costs at the time of capture.

![Azure for Students credit and cost baseline](../azureprojss/01-azure-student-subscription.png)

### 02 — Resource group

I created a dedicated resource group to organize the lab resources and provide a clear scope for role assignments and Activity Log review.

![Initial lab resource group overview](../azureprojss/02-azure-resource-group.png)

### 03 — Initial IAM review

I reviewed the existing assignments and their scopes, including inherited permissions. My interactive account had an inherited Owner assignment for administration. The later Reader and blob-data assignments were separate additions for the exercises below.

![Initial resource-group IAM role assignments](../azureprojss/03-azure-iam-role-assignments.png)

## 2. Create a managed identity and assign Reader

I created the user-assigned managed identity `mi-cloudsecurity-reader` in Canada Central and assigned it Reader at the resource-group scope. This exercise demonstrates selecting a role and its scope for an identity intended to view lab resources.

### 04 — Managed identity resource

![Managed identity listed in the lab resource group in Canada Central](../azureprojss/04-managed-identity-overview.png)

### 05 — Reader assignment

The IAM view shows the managed identity, the Reader role, and the assignment scope as this resource group. This verifies the assignment configuration; a running application using the identity was outside this exercise.

![Reader assigned to the managed identity at resource-group scope](../azureprojss/05-rbac-reader-role-assignment.png)

## 3. Configure secure storage

I configured a Standard StorageV2 account with locally redundant storage in Canada Central. The settings below were captured during creation and checked again in the deployed resource's overview.

| Setting | Lab configuration |
| --- | --- |
| Public network access | Enabled, restricted to selected virtual networks and IP addresses |
| Allowed client access | A selected public IP address, redacted in the evidence |
| Private endpoint | None configured |
| Secure transfer | Required |
| Minimum TLS version | 1.2 |
| Anonymous blob access | Disabled |
| Storage account key access | Disabled |
| Portal authorization preference | Microsoft Entra authorization |
| Copy-operation scope | Storage accounts in the same Microsoft Entra tenant |
| Encryption | Microsoft-managed keys |
| Infrastructure encryption | Not enabled |
| Blob and container soft delete | Enabled, seven-day retention |
| Blob versioning and point-in-time restore | Not enabled |
| Microsoft Defender for Storage | Not enabled in this lab |

### 06 — Network restrictions

The account retained a public endpoint, with access limited by the selected network/IP configuration. The screenshot also shows that no private endpoint was added.

![Storage networking configuration with selected networks and a redacted allowed IP](../azureprojss/06-storage-network-restrictions.png)

### 07 — Data protection

I enabled seven-day soft delete for blobs and containers. The creation form also shows seven-day soft delete for classic file shares. These are configuration results; the lab did not include a recovery test.

![Seven-day soft delete settings for blobs, containers, and classic file shares](../azureprojss/07-storage-data-protection.png)

### 08 — Security settings

Secure transfer and Microsoft Entra authorization were selected. Anonymous access and account-key access were disabled. The form shows TLS 1.2 as the minimum version.

![Storage security settings for transport and authorization](../azureprojss/08-storage-security-settings.png)

### 09 — Encryption

The selected encryption type was Microsoft-managed keys. The screenshot shows infrastructure encryption unchecked, so this project documents the selected account encryption rather than an additional infrastructure-encryption configuration.

![Microsoft-managed encryption selected during storage account creation](../azureprojss/09-storage-encryption.png)

### 10 — Configuration review

I reviewed the combined settings before deployment, including network restrictions, secure transfer, anonymous-access controls, and soft-delete retention.

![Storage account review and create configuration summary](../azureprojss/10-storage-configuration-review.png)

### 11 — Deployment result

The deployment completed successfully in the lab resource group.

![Storage account deployment succeeded](../azureprojss/11-secure-storage-deployment.png)

### 12 — Deployed resource review

The resource overview confirms the deployed settings, including disabled anonymous blob access, disabled account-key access, TLS 1.2, selected network access, and seven-day soft delete.

![Deployed storage account overview and security settings](../azureprojss/12-storage-account-overview.png)

## 4. Create the container and validate data access

I created `security-evidence` with a private anonymous-access level and used it for a small text-file upload exercise.

### 13 — Private blob container

![Security-evidence container with a private anonymous-access level](../azureprojss/13-private-blob-container.png)

### 14 — Access denied before the data role

When I attempted to list the container through Microsoft Entra authorization, the portal returned a permissions error. This occurred while my user account had an inherited Owner role for resource management.

![Blob listing denied through Microsoft Entra authorization before the data role](../azureprojss/14-blob-access-denied-before-rbac.png)

### 15 — Container-scoped data role

I assigned Storage Blob Data Contributor to my user at the `security-evidence` container scope. The screenshot shows the inherited Owner assignment and the separate data role with this resource as its scope.

Microsoft's [blob-data role documentation](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access) explains the explicit data-access assignment required for Microsoft Entra authorization. In this lab, choosing the container scope limited where this added role applied.

![Storage Blob Data Contributor role assigned at the container scope](../azureprojss/15-blob-data-contributor-rbac.png)

### 16 — Successful upload

After the role assignment, `azure-security-test.txt` appeared in the container. The portal identifies the authentication method as a Microsoft Entra user account and displays the uploaded file as a block blob.

![Successful upload of azure-security-test.txt using Microsoft Entra authorization](../azureprojss/16-blob-upload-success.png)

The [investigation document](02-security-investigations.md) connects these access results with the role-assignment event and the anonymous-access test.

## 5. Review the cost snapshot

### 25 — Cost verification

The Education overview displayed $0.00 in November costs and $100 out of $100 credit available. This records the portal's displayed value at the time of capture and does not establish charges after that point.

![Azure Education overview showing zero displayed November cost at capture](../azureprojss/25-azure-cost-verification.png)

## Validation summary

| Check | Observed result | Evidence |
| --- | --- | --- |
| Managed-identity role | Reader at resource-group scope | 05 |
| Storage deployment | Succeeded | 11 |
| Deployed account settings | Security and selected-network configuration visible | 12 |
| Container access before data-role assignment | Denied through Microsoft Entra authorization | 14 |
| Container access after data-role assignment | Test file successfully uploaded | 15–16 |
| Anonymous blob request | `PublicAccessNotPermitted` | [17](../azureprojss/17-anonymous-blob-access-denied.png) |
| Cost review | $0.00 displayed at capture | 25 |

