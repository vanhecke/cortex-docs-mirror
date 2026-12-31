# Potential data exfiltration risk due to abuse of SAS keys on a publicly exposed Azure Storage account configured with Shared key authorization and contains sensitive machine learning workspace data
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60001382
FType: Potential data exfiltration risk due to abuse of SAS keys on a publicly exposed Azure Storage account configured with Shared key authorization and contains sensitive machine learning workspace data
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/potential-data-exfiltration-risk-due-to-abuse-of-sas-keys-on-azure-storage-account-58fb53cb

## Description

Improperly configured Azure Storage accounts with public access and shared key authorization risk data exfiltration of sensitive machine learning workspace data. Attackers could exploit publicly accessible SAS keys to gain unauthorized access to the storage account. This allows them to download or modify sensitive data, leading to data breaches, intellectual property theft, and reputational damage. The risk increases significantly when the storage account contains sensitive machine learning model data or training datasets. Mitigate this risk by immediately disabling public access to the storage account. Transition to more secure authentication methods like Azure Active Directory (Azure AD) or managed identities. Implement role-based access control to grant least privilege access to necessary resources only. Restrict access to more granular permissions. Regularly review and revoke unnecessary SAS keys. Implement monitoring to detect unusual access patterns to the storage account.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to 'Storage Accounts' dashboard Select the reported storage account Under 'Data storage' section, Select 'Containers' Select the blob container you need to modify Click on 'Change access level' Set 'Public access level' to 'Private (no anonymous access)' Click on 'OK' [MISCONFIGURATION] To prevent Shared Key authorization for an Azure Storage account, follow bellow URL: https://learn.microsoft.com/en-us/azure/storage/common/shared-key-authorization-prevent [DATA_EXPOSURE] Make sure the resource is not exposed to public. Delete or move the sensitive data if it is mistakenly placed.
