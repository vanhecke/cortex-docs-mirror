# GCP Storage Bucket encryption not configured with Customer-Managed Encryption Key (CMEK)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60000870
FType: GCP Storage Bucket encryption not configured with Customer-Managed Encryption Key (CMEK)
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-storage-bucket-encryption-not-configured-with-customer-managed-encryption-key-cmek

## Description

Unencrypted with CMEK Google Cloud Storage buckets risk unauthorized access to sensitive data in case of platform compromise. Google's default encryption uses Google-managed keys, leaving the keys and therefore the data vulnerable to potential Google compromise. Using customer-managed encryption keys (CMEK) provides stronger security and regulatory compliance. Google Cloud Storage allows configuring bucket encryption with CMEKs for enhanced control and security. Failure to do so leaves data encrypted with Google-managed keys, exposing it to a wider attack surface. A compromised Google key management system could allow unauthorized access to data in all buckets using Google-managed encryption. The impact of this misconfiguration is the potential for unauthorized access to sensitive data stored in the bucket. This violates data privacy regulations and can lead to data breaches, financial loss, and reputational damage. CMEK provides stronger data protection by ensuring that only authorized entities with access to the customer-managed key can decrypt the data. Implement CMEK for all Google Cloud Storage buckets containing sensitive data. Regularly audit bucket configurations to ensure CMEKs are correctly configured and applied. Restrict access to the CMEK using appropriate Identity and Access Management (IAM) roles.

## Remediation

Manual steps: Google Cloud Storage Bucket - Manual remediation steps: To update the GCP storage bucket with customer-managed encryption, follow the below steps: Sign in to the Google Cloud Management Console. Navigate to the Cloud Storage Buckets page. Click on the name of the bucket where you want to enable customer-managed encryption. Under the 'Configuration' tab, under the 'Protection' section, select the 'Edit encryption type' option. A 'Edit encryption' dialogue box will appear. Select the 'Customer-managed encryption key' option. Under the 'Select a customer-managed key' dropdown, select the KMS key to be used for encryption. Click on 'SAVE'. Note: Make sure the storage bucket service account has cloudkms.cryptoKeyEncrypterDecrypter permissions to encrypt or decrypt with the selected key.
