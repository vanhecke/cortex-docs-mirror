# Data breach risk due to publicly accessible Azure Storage account containing sensitive information
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60001241
FType: Data breach risk due to publicly accessible Azure Storage account containing sensitive information
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/data-breach-risk-due-to-publicly-accessible-azure-storage-account-containing-sensitive-information

## Description

Publicly accessible Azure Storage accounts containing sensitive data pose a significant data breach risk. Unauthorized access and data exfiltration are highly probable. Attackers could exploit this attack path by leveraging publicly accessible storage accounts. Sensitive information stored within these accounts is readily available, leading to potential data breaches, reputational damage, and regulatory fines. Mitigate this risk by immediately restricting public access to the affected Azure Storage account. Implement robust access control mechanisms, such as role-based access control ('RBAC'), to limit access to authorized personnel only. Encrypt sensitive data both in transit and at rest. To prevent future occurrences, regularly audit Azure Storage account configurations for public accessibility. Enforce least privilege access controls and implement strong data loss prevention (DLP) measures. Regularly review and update security policies.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to 'Storage Accounts' dashboard Select the reported storage account Under 'Data storage' section, Select 'Containers' Select the blob container you need to modify Click on 'Change access level' Set 'Public access level' to 'Private (no anonymous access)' Click on 'OK' [MISCONFIGURATION] To change the default network access rule, follow below URL: https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security?tabs=azure-portal#change-the-default-network-access-rule [DATA_EXPOSURE] Make sure the resource is not exposed to public. Delete or move the sensitive data if it is mistakenly place
