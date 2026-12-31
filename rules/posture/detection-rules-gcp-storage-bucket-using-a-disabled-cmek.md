# GCP Storage bucket using a disabled CMEK
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_KMS_CRYPTO_KEYS
Clouds: GCP
FID: 60001438
FType: GCP Storage bucket using a disabled CMEK
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-storage-bucket-using-a-disabled-cmek

## Description

Google Cloud Storage buckets using disabled CMEK (Customer-Managed Encryption Keys) presents a significant data accessibility risk. A disabled CMEK renders data within the affected bucket inaccessible, resulting in potential data loss and operational disruption. Google Cloud Storage utilizes CMEK to encrypt data using customer-provided keys. Disabling a CMEK removes the ability to decrypt the encrypted data. Attackers exploiting this misconfiguration gain no direct access but the organization loses access to its own data. This severely impacts business operations and potentially violates compliance requirements. The impact of this misconfiguration includes complete data loss and significant operational downtime. Maintaining active CMEKs ensures data remains accessible while upholding encryption for enhanced security. Proactive key management is critical to avoid accidental deletion or compromise. To mitigate this, regularly audit the status of all CMEKs associated with Google Cloud Storage buckets. Ensure all CMEKs remain enabled and implement robust key management practices, including access control, rotation schedules, and backups. Promptly address any disabled CMEKs to restore data accessibility.

## Remediation

Log in to GCP console Navigate Cloud Storage Buckets page Click on the reported bucket Go to 'Configuration' tab Under 'Default encryption key', click on the key name Select the appropriate key version Click 'ENABLE'and then click 'ENABLE' in the pop up
