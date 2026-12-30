# Azure SQL database Transparent Data Encryption (TDE) encryption disabled

ID: posture/detection-rules-azure-sql-database-transparent-data-encryption-tde-encryption-disabled
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure SQL databases without Transparent Data Encryption (TDE) enabled are vulnerable to data breaches. Data at rest remains unencrypted, increasing the risk of unauthorized access and data exfiltration if the database server is compromised. TDE encrypts data at rest within an Azure SQL Database using a symmetric key. Disabling TDE removes this crucial layer of protection. An attacker gaining unauthorized access to the database server could directly access sensitive data without needing to decrypt it first. This significantly increases the impact of a successful breach. The impact of this misconfiguration is the exposure of sensitive data stored within the database. Maintaining TDE encryption ensures that even if an attacker compromises the database server, the data remains encrypted and inaccessible without the encryption key. This is a critical security control to protect against data breaches. Enable TDE for all Azure SQL databases. Regularly review the encryption status of your databases. Implement strong key management practices, including protecting the database encryption key and regularly rotating it to minimize the impact of potential key compromises.

## Response

Login to Azure Portal Click on SQL databases (Left Panel) Choose the reported database Under Security, Click on Transparent data encryption Set Data encryption to ON Click on Save
