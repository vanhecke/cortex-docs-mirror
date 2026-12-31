# Potential data exposure risk due to publicly exposed Azure Storage account containing sensitive high business impact machine learning data is not encrypted by CMK
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60001385
FType: Potential data exposure risk due to publicly exposed Azure Storage account containing sensitive high business impact machine learning data is not encrypted by CMK
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/potential-data-exposure-risk-due-to-publicly-exposed-azure-storage-account-containing-sensitive

## Description

Publicly accessible Azure storage accounts storing sensitive machine learning data pose a significant data exposure risk. Unauthorized access could compromise business-critical information and potentially lead to data breaches. Attackers could exploit misconfigured storage accounts lacking appropriate access controls. Successful exploitation would allow unauthorized retrieval of sensitive machine learning job logs and potentially facilitate further system compromises. This risk is exacerbated when data isn't encrypted using Customer-Managed Keys. Mitigate this risk by immediately encrypting the storage account using Customer-Managed Keys. This ensures that even if unauthorized access occurs, the data remains unreadable without the correct decryption key. Implement and regularly review access control lists to limit access to authorized users and services only. Restrict public access to the storage account. Enforce the use of role with least privilege access. Encrypt all sensitive data at rest using CMKs. Immediately remediate the misconfiguration to prevent further exposure.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to 'Storage Accounts' dashboard Select the reported storage account Under 'Data storage' section, Select 'Containers' Select the blob container you need to modify Click on 'Change access level' Set 'Public access level' to 'Private (no anonymous access)' Click on 'OK' [MISCONFIGURATION] Log in to Azure Portal Go to Storage accounts dashboard and Click on reported storage account Under the Settings menu, click on Encryption Select Customer Managed Keys Choose 'Enter key URI' and Enter 'Key URI' OR Choose 'Select from Key Vault', Enter 'Key Vault' and 'Encryption Key' Click on 'Save' [DATA_EXPOSURE] Make sure the resource is not exposed to public. Delete or move the sensitive data if it is mistakenly placed.
