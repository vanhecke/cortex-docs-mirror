# Azure storage account has a blob container with public access

ID: posture/detection-rules-azure-storage-account-has-a-blob-container-with-public-access
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Publicly accessible Azure blob containers pose a significant security risk, enabling unauthorized access to sensitive data stored within. This misconfiguration allows anyone on the internet to read or download data without authentication. Azure Blob Storage offers granular access control through shared access signatures or private endpoints. However, enabling 'Public access level' for a container bypasses these security measures, exposing the container and its contents to untrusted IPs. Attackers could easily exploit this to exfiltrate sensitive data, potentially leading to data breaches and regulatory violations. The impact of this misconfiguration includes data breaches, reputational damage, and financial losses. Strict access control is crucial for data protection; allowing public access unnecessarily increases the attack surface. Restricting access to authorized users and entities only minimizes the risk of unauthorized access and data compromise. To mitigate this, enforce the principle of least privilege. Disable 'Public access level' for all blob containers. Use shared access signatures (SAS) for controlled, time-limited access to specific data. Consider implementing private endpoints to restrict access to authorized networks. Regularly audit storage account configurations for unintended public access settings.

## Response

Log in to the Azure portal Navigate to 'Storage Accounts' dashboard Select the reported storage account Under 'Data storage' section, Select 'Containers' Select the blob container you need to modify Click on 'Change access level' Set 'Public access level' to 'Private (no anonymous access)' Click on 'OK'
