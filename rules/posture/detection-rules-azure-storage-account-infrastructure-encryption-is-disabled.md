# Azure storage account infrastructure encryption is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000899
FType: Azure storage account infrastructure encryption is disabled
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-infrastructure-encryption-is-disabled

## Description

Azure storage accounts lacking infrastructure encryption are vulnerable to data breaches. Disabling this feature leaves data encrypted only at the server level, increasing the risk of unauthorized access if the server-level encryption is compromised. Azure Storage accounts utilize infrastructure encryption as an additional security layer, encrypting data twice using distinct algorithms and keys. Disabling this setting reduces the overall security posture, making the data more susceptible to attacks targeting the server-level encryption. A successful attack could lead to data exfiltration or modification. The impact of this misconfiguration is the increased risk of data breaches, compromising sensitive information and potentially violating compliance regulations. Enabling infrastructure encryption provides stronger protection by adding an extra layer of encryption at the infrastructure level, significantly reducing the likelihood of successful attacks. Mitigate this risk by enabling infrastructure encryption on all Azure storage accounts. Regularly review and audit storage account configurations to ensure infrastructure encryption remains enabled. Prioritize enabling this feature for accounts containing sensitive data.

## Remediation

Manual steps: Azure Storage Account - Manual remediation steps: Configuring Infrastructure double encryption for Azure Storage accounts is only allowed during storage account creation. Once the storage account is provisioned, you cannot change the storage encryption. To create an Azure Storage account with Infrastructure double encryption, follow the below URL: https://learn.microsoft.com/en-us/azure/storage/common/infrastructure-encryption-enable NOTE: Using Infrastructure double encryption will have performance impact on the read and write speeds of Azure storage accounts due to the additional encryption process.
