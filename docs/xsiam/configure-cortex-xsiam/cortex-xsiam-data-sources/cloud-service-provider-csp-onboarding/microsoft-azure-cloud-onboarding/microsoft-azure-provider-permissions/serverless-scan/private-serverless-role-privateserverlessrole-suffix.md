# Private serverless role (PrivateServerlessRole-{suffix})

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Serverless Scan permissions > Private serverless role (PrivateServerlessRole-{suffix})
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/private-serverless-role-privateserverlessrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/private-serverless-role-privateserverlessrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/private-serverless-role-privateserverlessrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/private-serverless-role-privateserverlessrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan/private-serverless-role-privateserverlessrole-suffix
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure permissions that Cortex XSIAM requests for the Private serverless role (PrivateServerlessRole-{suffix}) in the Serverless Scan capability.

Custom Azure RBAC role that lets Cortex XSIAM approve the private endpoint connection used to scan private serverless functions. Azure Functions store their deployment package in an associated storage account, which in a hardened environment has public network access disabled. This role approves the private endpoint connection to that storage account so the serverless scanner can reach the package. It is a dedicated, single-permission role, separate from the base serverless scanning role, and is created only when you opt in to scanning private serverless functions.

|  |  |
| --- | --- |
| Created when | You opt in to private serverless function scanning. Requires serverless scanning to also be enabled. |
| Assigned to | Cortex XSIAM service principal. |
| Assignment scope | At account scope: A single subscription. At account group or organization scope: Each subscription within the management group used for onboarding, deployed through Azure Policy. |
| Where assigned | In your onboarded environment, not the outpost environment. |
| Used by | Cortex XSIAM serverless scanner, on each scan cycle, to approve the private endpoint connection to the storage account that holds the function deployment package. |

**`PrivateServerlessRole-{suffix}` permission:**

**Microsoft.Storage/storageAccounts/PrivateEndpointConnectionsApproval/action**
- Description: Approve the private endpoint connection request on a storage account. This lets Cortex XSIAM scan serverless functions whose deployment packages are stored in storage accounts that have public access disabled, so you get security coverage of your private Azure Functions without opening them to the internet. This is the least-privilege permission for that action: the role holds this one permission only, it is separate from the serverless scanning role that reads the function package, and it approves only the connection used for the scan. It does not access your data, keys, or blobs, and it does not change storage account configuration or network rules. Cortex XSIAM requests it only when you opt in to both serverless scanning and connecting to private serverless functions.
