# Sensitive data exposure risk due to publicly exposed Azure Storage account using an encryption key configured by access policy with privileged operations

ID: posture/detection-rules-sensitive-data-exposure-risk-due-to-publicly-exposed-azure-storage-account-using-an-encryption
Severity: Critical
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Publicly accessible Azure storage accounts encrypted with keys managed via access policies granting privileged operations pose a significant data exposure risk. Sensitive data within these accounts becomes vulnerable if attackers gain access to the encryption keys. Attackers might exploit misconfigured access policies to obtain 'read', 'write', or 'delete' permissions on the encryption key. This allows them to decrypt and exfiltrate sensitive data, potentially leading to data breaches, regulatory fines, and reputational damage. Mitigate this risk by implementing the principle of least privilege. Restrict access policies to only grant necessary permissions, such as 'read' for authorized users and denying all other operations. Regularly review and audit these policies to ensure they align with business requirements. Immediately revoke excessive permissions from access policies granting 'write' or 'delete' access to encryption keys. Implement strong access controls and multi-factor authentication for all accounts managing storage encryption.

## Response

[MISCONFIGURATION] Log in to Azure Portal Navigate to your Storage account and display the Encryption settings Keep note of the Key vault and Key used Navigate to the Key Vault resource noted Select Access policies, select the key noted Click on Edit and make sure only required permissions are checked instead of Select all and only required operations are selected instead of privileged operations as per business requirement. [PUBLIC_ACCESS] Log in to the Azure portal Navigate to 'Storage Accounts' dashboard Select the reported storage account Under 'Data storage' section, Select 'Containers' Select the blob container you need to modify Click on 'Change access level' Set 'Public access level' to 'Private (no anonymous access)' Click on 'OK' [DATA_EXPOSURE] Make sure the resource is not exposed to public. Delete or move the sensitive data if it is mistakenly place
