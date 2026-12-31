# Azure Storage Account without Secure transfer enabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000081
FType: Azure Storage Account without Secure transfer enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-without-secure-transfer-enabled

## Description

Azure Storage accounts without Secure Transfer enabled are vulnerable to data breaches. Disabling this feature allows access via insecure HTTP, exposing sensitive data during transit to interception and unauthorized modification. The service setting "Secure Transfer Required" in Azure Storage Accounts enforces secure connections (HTTPS) for all data transfers. Disabling it exposes data to man-in-the-middle attacks and eavesdropping, compromising data confidentiality and integrity. Attackers can intercept data transmitted over HTTP, leading to data theft or manipulation. The impact of this misconfiguration is significant data exposure, potentially leading to data breaches, regulatory non-compliance, and reputational damage. Enforcing HTTPS protects data in transit, ensuring only authorized users can access storage accounts securely. This best practice minimizes the attack surface and strengthens the overall security posture. Mitigate this risk by enabling "Secure Transfer Required" for all Azure Storage Accounts. Regularly audit storage account configurations to ensure compliance. Consider implementing network segmentation and intrusion detection systems for added protection.

## Remediation

To enable secure transfer feature on your storage account, follow below URL: https://learn.microsoft.com/en-gb/azure/storage/common/storage-require-secure-transfer#require-secure-transfer-for-an-existing-storage-account
