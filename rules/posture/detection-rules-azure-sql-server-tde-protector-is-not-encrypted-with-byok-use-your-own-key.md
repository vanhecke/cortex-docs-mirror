# Azure SQL server TDE protector is not encrypted with BYOK (Use your own key)

ID: posture/detection-rules-azure-sql-server-tde-protector-is-not-encrypted-with-byok-use-your-own-key
Severity: Medium
Type: Detection
MITRE: T1486 (T1486) (T1486)
Tactics: TA0040 (TA0040) (TA0040)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure SQL servers lacking encryption of Transparent Data Encryption (TDE) protectors with Bring Your Own Key (BYOK) represent a significant security risk. Untrusted entities could potentially gain access to sensitive data if the default encryption key is compromised. Transparent Data Encryption (TDE) protects data at rest using a Database Encryption Key (DEK). However, relying on Microsoft-managed keys for protecting the DEK introduces a single point of failure and reduces organizational control. An attacker gaining access to the Microsoft-managed key could decrypt the entire database. A successful compromise could result in unauthorized access to sensitive customer data, leading to data breaches, regulatory fines, and reputational damage. Implementing BYOK ensures that the organization retains complete control and management of the encryption keys, minimizing the risk of unauthorized access. This strengthens the overall security posture and enhances data sovereignty. To mitigate this risk, enforce the use of BYOK for all Azure SQL server TDE protectors. Regularly audit and monitor key management practices to ensure compliance. Implement strong access controls to the Key Vault containing the customer-managed keys, restricting access to only authorized personnel.

## Response

Manual steps: Azure SQL Server - Manual remediation steps: Log in to the Azure Portal Navigate to 'SQL servers' dashboard, and select the SQL server instance you want to modify In the left menu under 'Security', select 'Transparent data encryption' Select Customer-managed key > Select a key > Change key In Key vault, select an existing key vault or create new key vault In Key, select an existing key or create a new key In Version, select an existing version or create new version OR Select Customer-managed key > Enter a key identifier In Key identifier add key vault URI, if URI is already noted. Click on 'Save'
