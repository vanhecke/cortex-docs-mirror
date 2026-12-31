# Azure Storage Account Container with activity log has BYOK encryption disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000406
FType: Azure Storage Account Container with activity log has BYOK encryption disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-container-with-activity-log-has-byok-encryption-disabled

## Description

Azure Storage accounts storing activity logs with BYOK encryption disabled represent a significant security risk. Disabling BYOK leaves sensitive log data vulnerable to unauthorized access if the storage account is compromised. Azure Storage Accounts offer BYOK encryption for containers, allowing customers to manage encryption keys. Disabling this setting means Microsoft manages the encryption keys, increasing the risk of data breaches if Microsoft's infrastructure is compromised or if keys are improperly handled. Attackers gaining access could exfiltrate sensitive operational data logged within the containers. A successful compromise could lead to data exfiltration, potentially revealing sensitive information about system activity, configurations, and potentially impacting compliance efforts. BYOK provides a crucial layer of security by placing control of the encryption keys directly with the organization. To mitigate this misconfiguration, enable BYOK encryption for all storage account containers storing activity logs. Regularly review and update encryption keys, following key rotation best practices. Implement robust access controls limiting access to only authorized personnel and systems.

## Remediation

Log in to Azure Portal Go to Storage accounts dashboard and Click on reported storage account Under the Settings menu, click on Encryption Select Customer Managed Keys Choose 'Enter key URI' and Enter 'Key URI' OR Choose 'Select from Key Vault', Enter 'Key Vault' and 'Encryption Key' Click on 'Save'
