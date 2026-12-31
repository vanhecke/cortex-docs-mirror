# OCI Block Storage Block Volumes are not encrypted with a Customer Managed Key (CMK)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_BLOCK_STORAGE_VOLUME
Clouds: OCI
FID: 60000475
FType: OCI Block Storage Block Volumes are not encrypted with a Customer Managed Key (CMK)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-block-storage-block-volumes-are-not-encrypted-with-a-customer-managed-key-cmk

## Description

OCI Block Storage volumes lacking Customer Managed Key (CMK) encryption could have risk of sensitive data being accessed or compromised by unauthorized. Failure to encrypt these volumes with a Customer Managed Key (CMK) leaves sensitive data vulnerable. Data stored within unencrypted Block Storage volume is vulnerable to unauthorized access if the underlying volume is compromised. OCI Block Storage offers encryption using Customer Managed Keys (CMKs). However, relying solely on the default provider-managed keys exposes data to potential compromise if the provider's key management system is breached. Attackers could gain unauthorized access to sensitive information stored on unencrypted volumes. Data breaches resulting from this misconfiguration can lead to significant financial losses, reputational damage, and legal repercussions. Encrypting volumes with CMKs ensures only authorized users with access to the key can decrypt and access the data, significantly mitigating these risks. To remediate, explicitly encrypt all OCI Block Storage volumes with a CMK. Regularly audit encryption settings to ensure ongoing compliance. Implement robust key management practices, including regular key rotation and access control lists, to maintain a strong security posture.

## Remediation

Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Click Assign next to Encryption Key: Oracle managed key. Select a Vault from the appropriate compartment Select a Master Encryption Key Click Assign
