# Security Investigations

[Back to the project overview](../README.md) · [Lab build and validation](01-lab-build.md)

These investigations examine controlled lab activity: a permissions change, a deployment failure, and a configuration update. Each conclusion is tied to the screenshots that support it.

## Investigation 1: Explain denied blob access and verify the role change

### Question

Why was my user account unable to list blob contents, and what changed when the upload became possible?

### Evidence and sequence

| Step | Observation | Evidence |
| --- | --- | --- |
| Initial request | The container returned a permissions error while the portal used Microsoft Entra authorization. | [14](../azureprojss/14-blob-access-denied-before-rbac.png) |
| Permission change | Storage Blob Data Contributor was assigned to my user at the container scope. The inherited Owner role was also visible. | [15](../azureprojss/15-blob-data-contributor-rbac.png) |
| Authorized test | The text file appeared in the container after the change. | [16](../azureprojss/16-blob-upload-success.png) |
| Anonymous test | An unsigned request to the blob URL returned `PublicAccessNotPermitted`. | 17 |
| Audit review | The Activity Log included a successful role-assignment operation; the event details identified the role, actor, resource, and scope. | 18–19 |

### 17 — Anonymous access test

The response explicitly states that public access is not permitted on the storage account. This is evidence of the result of this unsigned request. The successful authenticated upload and blocked anonymous request exercise different access paths.

![Unsigned blob request blocked with PublicAccessNotPermitted](../azureprojss/17-anonymous-blob-access-denied.png)

### 18 — Activity Log overview

I reviewed events scoped to `RG-CloudSecurity-Lab` and located the role-assignment operation among the deployment and resource-management events.

![Resource-group Activity Log containing role assignments and deployment events](../azureprojss/18-azure-activity-log-overview.png)

### 19 — Role-assignment event details

The event shows `Create role assignment`, the Storage Blob Data Contributor role, the initiating user, and a resource path scoped to the lab container. I used these fields to connect the permissions change with the access exercise.

![Activity Log details of the Storage Blob Data Contributor assignment](../azureprojss/19-rbac-activity-investigation.png)

### Conclusion

The observations are consistent with missing blob-data permissions for Microsoft Entra authorization. Assigning the container-scoped data role was followed by a successful upload. The original management role and the added data role were distinct; the added role did not replace my inherited Owner assignment.

Microsoft describes the explicit [role assignment for blob-data access](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access). The operational lesson from this exercise was to inspect the authentication method and the data role's scope when troubleshooting access.

## Investigation 2: Diagnose an Azure deployment denial

### Question

What caused the managed-identity deployment to fail validation?

### 20 — Summary view

The event was `Validate Deployment`. The summary reported `InvalidTemplateDeployment` and attributed the failure to a policy violation. That message established the category of failure but did not provide the full explanation.

![Failed deployment validation with a policy-violation summary](../azureprojss/20-azure-policy-denial-investigation.png)

### 21 — JSON analysis

I examined the detailed JSON and identified the relevant fields:

| Field | Observed value or meaning |
| --- | --- |
| Status | `Failed` |
| Substatus | `BadRequest`, HTTP 400 |
| Outer error code | `InvalidTemplateDeployment` |
| Nested error code | `RequestDisallowedByAzure` |
| Target | `mi-cloudsecurity-reader` |
| Explanation | Azure restricted deployment to a set of regions available to this subscription. |

![Deployment-event JSON showing RequestDisallowedByAzure and the regional restriction](../azureprojss/21-azure-policy-json-investigation.png)

### Resolution and conclusion

The completed managed identity was deployed in Canada Central, as shown in [screenshot 04](../azureprojss/04-managed-identity-overview.png). The error text supports a regional deployment restriction imposed by Azure. The evidence does not identify the rejected region, so the documented result is the denial diagnosis and the completed resource in Canada Central.

This exercise demonstrated moving from a broad error message to its nested cause. It documents investigation of an existing platform restriction, rather than authoring a custom policy definition or initiative.

## Investigation 3: Trace a configuration change

### Question

Can a deliberate resource-group configuration change be traced to its operation, actor, timestamp, and result?

### 22 — Resource-group tag

I added the tag `Environment = SecurityLab` to `RG-CloudSecurity-Lab`. The Tags view shows the saved value and no pending changes.

![Resource group tagged Environment equals SecurityLab](../azureprojss/22-resource-group-security-tag.png)

### 23 — Write tags event

I opened the corresponding `Write tags` event and reviewed the resource, operation name, timestamp, and initiating account. The resource path points to the tags resource under the lab resource group.

![Write tags event identifying the affected resource and initiating account](../azureprojss/23-configuration-change-investigation.png)

### 24 — Confirm the operation result

The refreshed Activity Log shows `Write tags` with a `Succeeded` status. Together with the saved tag, this connects the intended configuration change with the recorded administrative operation.

![Activity Log showing the successful Write tags operation](../azureprojss/24-security-audit-events.png)

### Conclusion

The tag change was traceable through the Activity Log. Reviewing who initiated a change, which resource was affected, when it occurred, and whether it succeeded provides a repeatable starting point for evaluating unexpected administrative activity.

The event in this exercise was an intentional lab change. The screenshots document manual investigation rather than an automated alert or a confirmed malicious action.

## Logging boundary

Azure's [Activity Log documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log) describes its focus on management operations. This project uses those administrative events to investigate role assignments, deployment validation, and tag updates. The blob upload and anonymous-access outcomes were verified directly in the portal/browser; these screenshots do not establish that individual blob requests were ingested into a separate log analytics or SIEM system.

## Investigation summary

| Investigation | Finding | Evidence |
| --- | --- | --- |
| Blob access and RBAC | The data-role assignment was followed by a successful authenticated upload; the unsigned request was denied. | 14–19 |
| Deployment denial | Nested JSON identified an Azure regional restriction; the managed identity was completed in Canada Central. | 04, 20–21 |
| Configuration change | The saved tag matched a successful `Write tags` administrative event. | 22–24 |

