# OCI boot volume is not encrypted with Customer Managed Key (CMK)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_BLOCK_STORAGE_BOOT_VOLUME
Clouds: OCI
FID: 60000903
FType: OCI boot volume is not encrypted with Customer Managed Key (CMK)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-boot-volume-is-not-encrypted-with-customer-managed-key-cmk

## Description

Unencrypted Oracle Cloud Infrastructure (OCI) boot volumes pose a significant security risk, allowing unauthorized access to sensitive data residing on the attached "Virtual Machine" instances. OCI boot volumes store critical operating system and application data. Failure to encrypt these volumes with a Customer Managed Key (CMK) leaves data vulnerable to theft or unauthorized modification if the "Virtual Machine" instance is compromised. Attackers could gain access to sensitive information without needing to breach the encryption protecting the data at rest. The impact of this misconfiguration is data exposure and potential breaches leading to regulatory fines, reputational damage, and financial loss. Encrypting boot volumes with a CMK ensures data confidentiality even if the underlying "Virtual Machine" is compromised, significantly reducing the risk of data breaches. It also provides stronger control over key management. To mitigate this risk, implement a policy mandating encryption of all OCI boot volumes using CMKs. Regularly review and audit "Virtual Machine" configurations to ensure compliance. Implement robust key management practices, including access control and regular key rotation, for the CMKs used to encrypt boot volumes.

## Remediation

Log in to the OCI Console. Switch to the Region of the reported resource from the Region drop-down in top-right corner. Type the reported boot volume name into the Search box at the top of the Console. Click on the reported boot volume from the search results. Next to "Encryption Key", click on "Assign". Choose the Vault Compartment, Vault, Master Encryption Key Compartment and Master Encryption Key. Click Assign.
