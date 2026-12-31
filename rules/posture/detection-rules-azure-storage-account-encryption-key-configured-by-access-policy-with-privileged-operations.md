# Azure Storage account encryption key configured by access policy with privileged operations
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000835
FType: Azure Storage account encryption key configured by access policy with privileged operations
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-encryption-key-configured-by-access-policy-with-privileged-operations

## Description

Azure Storage accounts with encryption keys configured via access policies granting privileged operations present a significant security risk. Improperly configured access policies allow unauthorized entities to manipulate or delete encrypted data. Azure Storage account encryption keys are managed through access policies. Granting privileged write or delete access to these policies enables malicious actors to modify or remove encrypted data, bypassing intended security controls. An attacker exploiting this misconfiguration could exfiltrate sensitive data or disrupt operations. The impact of this misconfiguration includes data breaches, data loss, and service disruption. Restricting access to encryption keys ensures only authorized entities with necessary permissions can interact with them, minimizing the risk of unauthorized data manipulation or deletion. This is crucial for maintaining data integrity and confidentiality. To mitigate this risk, implement the principle of least privilege. Grant only the minimum necessary permissions to access policies associated with storage account encryption keys. Regularly review and audit access policies to identify and remove unnecessary privileges. Employ strong authentication and authorization mechanisms to protect access to these policies.

## Remediation

Log in to Azure Portal Navigate to your Storage account and display the Encryption settings Keep note of the Key vault and Key used Navigate to the Key Vault resource noted Select Access policies, select the key noted Click on Edit and make sure only required permissions are checked instead of Select all and only required operations are selected instead of privileged operations as per business requirement.
