# Potential data exposure risk due to a publicly exposed Azure Storage account not configured with secure transfer and contains sensitive machine learning workspace data
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60001381
FType: Potential data exposure risk due to a publicly exposed Azure Storage account not configured with secure transfer and contains sensitive machine learning workspace data
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/potential-data-exposure-risk-due-to-a-publicly-exposed-azure-storage-account-not-configured-with

## Description

Publicly accessible Azure storage accounts lacking secure transfer settings pose a significant data exposure risk, particularly when containing sensitive machine learning workspace data. Unauthorized access could lead to data breaches and compromise sensitive information. Attackers could exploit the lack of secure transfer ('https') to intercept data transmitted to or from the storage account using HTTP. This exposes the data in transit to eavesdropping and manipulation. Compromised data could lead to intellectual property theft, regulatory violations, and reputational damage. Mitigate this risk by immediately enabling secure transfer ('https') for all Azure storage accounts containing sensitive data. This ensures all communication is encrypted, preventing unauthorized access during transmission. Implement strong access controls, limiting access only to authorized users and applications. To prevent future occurrences, regularly audit storage account configurations for public accessibility and secure transfer settings. Implement a policy requiring secure transfer for all storage accounts holding sensitive data and enforce least privilege access controls.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to 'Storage Accounts' dashboard Select the reported storage account Under 'Data storage' section, Select 'Containers' Select the blob container you need to modify Click on 'Change access level' Set 'Public access level' to 'Private (no anonymous access)' Click on 'OK' [MISCONFIGURATION] To enable secure transfer feature on your storage account, follow below URL: https://learn.microsoft.com/en-gb/azure/storage/common/storage-require-secure-transfer#require-secure-transfer-for-an-existing-storage-account [DATA_EXPOSURE] Make sure the resource is not exposed to public. Delete or move the sensitive data if it is mistakenly placed.
