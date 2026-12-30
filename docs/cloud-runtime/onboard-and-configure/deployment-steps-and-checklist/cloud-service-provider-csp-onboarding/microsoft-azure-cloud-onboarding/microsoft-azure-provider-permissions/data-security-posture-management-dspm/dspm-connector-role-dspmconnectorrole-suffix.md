# DSPM Connector Role (dspmConnectorRole-{suffix})

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Data Security Posture Management (DSPM) permissions > DSPM Connector Role (dspmConnectorRole-{suffix})
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/dspm-connector-role-dspmconnectorrole-suffix
Products: cortex-cloud-runtime, cortex-cloud
Summary: Review the Microsoft Azure permissions that Cortex Cloud requests for the DSPM Connector Role (dspmConnectorRole-{suffix}) in the Data Security Posture Management (DSPM) capability.
Custom Azure RBAC role granting permission to approve storage account private endpoint connections and read storage blob and file share data. Required for the DSPM clone-scan workflow which clones customer SQL databases into the Cortex Cloud resource group for offline scanning.

|  |  |
| --- | --- |
| Created when | DSPM capability enabled. |
| Assigned to | Cortex Cloud Service Principal. |
| Assignment scope | Subscription. |
| Used by | Cortex Cloud DSPM scanner to set up the clone-scan workflow, approve private endpoints, and read storage data. |

**`dspmConnectorRole-{suffix}` permissions:**

| Permission | Description |
| --- | --- |
| Microsoft.Sql/managedInstances/databases/write | Configure SQL Managed Instance database settings. Cortex Cloud uses this permission to enable data classification and sensitivity labeling for data security posture management. |
| Microsoft.Sql/servers/databases/write | Copy and manages SQL databases within Palo Alto Networks' Azure SQL servers. Cortex Cloud uses this to create temporary database copies for data classification and sensitive data discovery, enabling scanning without impacting production databases. |
| Microsoft.Storage/storageAccounts/blobServices/containers/blobs/read | Read blob data to perform DSPM data classification and sensitive data discovery scanning |
| Microsoft.Storage/storageAccounts/fileServices/fileShares/files/read | Read file share data to perform DSPM data classification and sensitive data discovery scanning |
| Microsoft.Storage/storageAccounts/PrivateEndpointConnectionsApproval/action | Approve private endpoint connections to storage accounts located in private networks. Cortex Cloud uses this to establish secure, private connectivity for DSPM scanning operations, ensuring that data classification can be performed on storage accounts that are not publicly accessible. |
