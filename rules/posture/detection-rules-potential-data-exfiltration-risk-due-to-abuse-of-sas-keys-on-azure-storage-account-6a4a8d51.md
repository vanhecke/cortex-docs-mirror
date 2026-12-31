# Potential data exfiltration risk due to abuse of SAS keys on a publicly exposed Azure Storage account configured with Shared key authorization and contains sensitive data
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60001252
FType: Potential data exfiltration risk due to abuse of SAS keys on a publicly exposed Azure Storage account configured with Shared key authorization and contains sensitive data
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/potential-data-exfiltration-risk-due-to-abuse-of-sas-keys-on-azure-storage-account-6a4a8d51

## Description

Unauthorized access to sensitive data stored in Azure Storage accounts is a significant security concern. Publicly accessible storage accounts using Shared Access Signature (SAS) keys for authorization create a vulnerability for data exfiltration. Attackers could exploit publicly exposed SAS keys to gain unauthorized access to sensitive data within the storage account. This exposes the organization to data breaches, regulatory non-compliance, and reputational damage. The risk is heightened when sensitive data is stored within these accounts. Mitigate this risk by immediately removing public access permissions from the affected storage account. Implement role-based access control ('RBAC') to grant granular permissions, restricting access to authorized users only. Transition from SAS key authorization to more secure methods like Managed Identities or Azure Active Directory authentication. To prevent future occurrences, regularly review storage account configurations, ensuring only necessary permissions are granted. Proactively monitor for unauthorized access attempts and implement robust logging and alerting mechanisms. Immediately revoke any compromised SAS keys.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to 'Storage Accounts' dashboard Select the reported storage account Under 'Data storage' section, Select 'Containers' Select the blob container you need to modify Click on 'Change access level' Set 'Public access level' to 'Private (no anonymous access)' Click on 'OK' [MISCONFIGURATION] To change the default network access rule, follow below URL: https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security?tabs=azure-portal#change-the-default-network-access-rule [MISCONFIGURATION] To prevent Shared Key authorization for an Azure Storage account, follow bellow URL: https://learn.microsoft.com/en-us/azure/storage/common/shared-key-authorization-prevent [DATA_EXPOSURE] Make sure the resource is not exposed to public. Delete or move the sensitive data if it is mistakenly place
