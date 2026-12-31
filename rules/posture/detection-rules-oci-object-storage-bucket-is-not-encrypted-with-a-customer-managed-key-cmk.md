# OCI Object Storage Bucket is not encrypted with a Customer Managed Key (CMK)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_OBJECT_STORAGE_BUCKET
Clouds: OCI
FID: 60000474
FType: OCI Object Storage Bucket is not encrypted with a Customer Managed Key (CMK)
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-object-storage-bucket-is-not-encrypted-with-a-customer-managed-key-cmk

## Description

Unencrypted OCI Object Storage buckets pose a significant risk of data breaches, as sensitive data stored within them lacks the protection of customer-managed encryption keys. This misconfiguration allows unauthorized access to sensitive information if the bucket's access control lists are compromised. Object Storage buckets are used to store various data types, including sensitive business information. Using a Customer Managed Key (CMK) for encryption adds a crucial layer of security by allowing you to control the key lifecycle. Without CMK encryption, data is protected only by Oracle's key management, leaving it vulnerable to potential data exfiltration if Oracle's infrastructure is compromised. Data breaches resulting from this misconfiguration could lead to significant financial losses, regulatory fines, and reputational damage. Implementing CMK encryption ensures that only authorized entities with access to the CMK can decrypt and access the data, significantly reducing the risk of unauthorized access. To mitigate this risk, ensure all OCI Object Storage buckets are encrypted using a Customer Managed Key (CMK). Regularly review bucket encryption settings and ensure CMKs are rotated according to best practices. Implement strong access control policies on the buckets and CMKs themselves to limit access only to authorized personnel.

## Remediation

Manual steps: OCI Object Storage Bucket - Manual remediation steps: Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Click Assign next to Encryption Key: Oracle managed key. Select a Vault from the appropriate compartment Select a Master Encryption Key Click Assign
