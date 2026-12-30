# Azure Storage account not configured with SAS expiration policy

ID: posture/detection-rules-azure-storage-account-not-configured-with-sas-expiration-policy
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Storage accounts lacking SAS expiration policies present a significant security risk. Improperly configured or missing SAS expiration policies allow attackers to maintain unauthorized access to storage resources for extended periods. Shared Access Signatures (SAS) provide delegated access to Azure Storage. Without expiration policies, compromised SAS tokens could grant persistent access, enabling data breaches, unauthorized modifications, or denial-of-service attacks. Attackers could exploit this to exfiltrate sensitive data or disrupt operations. The impact of this misconfiguration includes data loss, unauthorized data access, regulatory non-compliance, and reputational damage. Implementing SAS expiration policies limits the window of opportunity for attackers, reducing the risk and impact of a compromised token. Strong security mandates timely expiration of access tokens. Mitigate this risk by enforcing short-lived SAS tokens. Configure Azure Storage accounts to automatically generate SAS tokens with appropriately short validity periods. Regularly review and update SAS policies to ensure they align with your security requirements.

## Response

To configure an expiration policy for shared access signatures for the reported Storage account, follow bellow URL: https://learn.microsoft.com/en-us/azure/storage/common/sas-expiration-policy
