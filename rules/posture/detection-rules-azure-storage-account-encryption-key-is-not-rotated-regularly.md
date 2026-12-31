# Azure Storage account encryption key is not rotated regularly
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000834
FType: Azure Storage account encryption key is not rotated regularly
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-encryption-key-is-not-rotated-regularly

## Description

Azure Storage accounts using encryption keys not rotated regularly pose a significant security risk. Failure to rotate encryption keys leaves data vulnerable for extended periods if a key is compromised. Azure Storage accounts utilize customer-managed keys or Microsoft-managed keys for encryption. Regular key rotation ensures that even if a key is compromised, only a limited window of data is at risk. Lack of rotation significantly increases the potential for data breaches and unauthorized access, impacting confidentiality and integrity. A compromised encryption key allows attackers to decrypt and access sensitive data stored within the affected Azure Storage accounts. This breach could lead to data exfiltration, regulatory fines, and reputational damage. Regular rotation mitigates this risk by limiting the impact of a compromised key. To remediate this misconfiguration, implement automated key rotation schedules. Establish a defined rotation frequency based on risk assessment (e.g., monthly, quarterly). Use Azure Key Vault to manage and rotate keys securely, leveraging its auditing capabilities for compliance and monitoring.

## Remediation

Manual steps: Azure Storage Account - Manual remediation steps: To configure Stroage account encryption key rotation; refer below URL: https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-configure-existing-account?tabs=azure-portal#configure-encryption-for-automatic-updating-of-key-versions NOTE: Azure Storage checks the key vault for a new key version only once daily. When you rotate a key, be sure to wait 24 hours before disabling the older version.
