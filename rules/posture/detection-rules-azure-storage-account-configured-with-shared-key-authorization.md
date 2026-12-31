# Azure Storage account configured with Shared Key authorization
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000830
FType: Azure Storage account configured with Shared Key authorization
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-configured-with-shared-key-authorization

## Description

Azure Storage accounts using Shared Key authorization are vulnerable to unauthorized access. Shared Key authorization, including access via Shared Access Signatures (SAS) tokens, allows access for any entity possessing the key, increasing the risk of data breaches. Failing to utilize Azure Active Directory (Azure AD) authentication instead of Shared Key exposes the storage account to attacks from malicious actors who obtain the shared key, potentially leading to data exfiltration, modification, or deletion. Misconfiguration of storage account authorization can result in significant data loss, regulatory fines, and reputational damage. Using Azure AD authentication provides stronger security through identity and access management, minimizing the risk of compromised credentials. Implement Azure AD authentication for all Azure Storage accounts. Revoke any existing Shared Keys and SAS tokens. Regularly audit access permissions and enforce the principle of least privilege. Consider using Managed Identities for applications accessing storage.

## Remediation

To prevent Shared Key authorization for an Azure Storage account, follow bellow URL: https://learn.microsoft.com/en-us/azure/storage/common/shared-key-authorization-prevent
