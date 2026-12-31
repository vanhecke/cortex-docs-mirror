# Azure Storage account soft delete is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000531
FType: Azure Storage account soft delete is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-soft-delete-is-disabled

## Description

Azure Storage accounts lacking soft delete functionality risk data loss and potential breaches. Accidental deletion of sensitive data, including access logs and financial information, can severely impact business operations and compliance. Azure Storage's soft delete feature provides a safety net by retaining deleted data for a specified period, allowing recovery from accidental deletions or malicious actions. Disabling this feature removes this crucial protection, increasing the risk of permanent data loss and potential regulatory non-compliance. Attackers could exploit this misconfiguration to permanently delete critical data, leading to business disruption and reputational damage. The impact of this misconfiguration extends beyond data loss; it can lead to significant financial penalties for regulatory non-compliance, legal issues from data breaches, and loss of customer trust. Enabling soft delete is a crucial best practice for maintaining data integrity and minimizing the consequences of accidental or malicious data deletion. To mitigate this risk, enable soft delete for all Azure Storage accounts. Configure the retention period based on organizational requirements and compliance standards. Regularly review and update these settings to ensure they align with evolving security needs and business practices. Monitor for any unusual deletion patterns to proactively detect and respond to potential threats.

## Remediation

Manual steps: Azure Storage Account - Manual remediation steps: To enable Soft delete on your storage account, follow below URL: https://learn.microsoft.com/en-gb/azure/storage/blobs/soft-delete-blob-enable?tabs=azure-portal#enable-blob-soft-delete
