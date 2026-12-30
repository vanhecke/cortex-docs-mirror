# Azure Storage account with cross tenant replication enabled

ID: posture/detection-rules-azure-storage-account-with-cross-tenant-replication-enabled
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Storage accounts with cross-tenant replication enabled pose a significant security risk. Enabling this feature allows data replication across multiple Azure tenants, increasing the attack surface and the potential for unauthorized data access. Cross-tenant replication in Azure Storage accounts replicates data between tenants. Untrusted tenants could potentially gain access to sensitive data if a compromise occurs within a replicated tenant. This misconfiguration increases the risk of data breaches, leaks, and regulatory non-compliance. The impact of this misconfiguration includes unauthorized data access, data exfiltration, and potential legal repercussions due to compliance violations. Disabling cross-tenant replication limits the blast radius of a security compromise, restricting data exposure to a single tenant. This best practice strengthens the overall security posture of the organization. To mitigate this risk, disable cross-tenant replication on all Azure Storage accounts unless explicitly required for business continuity. Regularly review and audit storage account configurations to ensure this setting remains disabled where appropriate. Implement robust access controls to further limit data exposure.

## Response

Manual steps: Azure Storage Account - Manual remediation steps: Log in to Azure Portal Go to Storage Account dashboard Click on the reported Storage Account Under 'Data management', select 'Object replication' Select 'Advanced settings' Uncheck 'Allow cross-tenant replication' Click on 'OK'
