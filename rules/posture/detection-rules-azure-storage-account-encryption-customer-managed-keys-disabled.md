# Azure Storage account Encryption Customer Managed Keys Disabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000500
FType: Azure Storage account Encryption Customer Managed Keys Disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-encryption-customer-managed-keys-disabled

## Description

Azure Storage accounts lacking Customer Managed Keys (CMKs) for encryption present a significant security risk. Disabling CMKs means Microsoft manages encryption keys, reducing organizational control over sensitive data stored within the account. Azure Storage accounts utilize encryption at rest, either via Microsoft-managed keys or customer-managed keys. Without CMKs, the organization loses direct control over key management, increasing the risk of data breaches if Microsoft's key management systems are compromised. Attackers gaining access to the storage account could directly access unencrypted data. Data breaches resulting from this misconfiguration could expose sensitive information, leading to regulatory fines, reputational damage, and loss of customer trust. Using CMKs ensures that only authorized personnel within the organization can manage encryption keys, providing stronger control and mitigating the risks associated with key compromise. To remediate this, enable CMKs for all Azure Storage accounts. Integrate key management into existing security processes, regularly rotate keys, and utilize robust access control mechanisms to limit who can manage these keys. This ensures stronger control over data encryption and reduces the risk of data breaches.

## Remediation

Log in to Azure Portal Go to Storage accounts dashboard and Click on reported storage account Under the Settings menu, click on Encryption Select Customer Managed Keys Choose 'Enter key URI' and Enter 'Key URI' OR Choose 'Select from Key Vault', Enter 'Key Vault' and 'Encryption Key' Click on 'Save'
