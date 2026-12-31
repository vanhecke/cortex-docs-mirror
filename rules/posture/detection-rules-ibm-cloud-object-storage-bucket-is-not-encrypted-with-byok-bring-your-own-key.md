# IBM Cloud Object Storage bucket is not encrypted with BYOK (bring your own key)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_CLOUD_OBJECT_STORAGE_BUCKET; IBM_KEY_PROTECT_REGISTRATION
Clouds: IBM_CLOUD
FID: 60000799
FType: IBM Cloud Object Storage bucket is not encrypted with BYOK (bring your own key)
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-object-storage-bucket-is-not-encrypted-with-byok-bring-your-own-key

## Description

IBM Cloud Object Storage encrypts every bucket at rest by default using keys that IBM manages. Bring your own key (BYOK) replaces that provider-managed key with a root key held in Key Protect or Hyper Protect Crypto Services, which the account owner controls. IBM records a registration linking the key to the bucket CRN. This policy identifies Object Storage buckets that have no such registration and therefore rely solely on provider-managed encryption. Buckets in nine regional location constraints are excluded because customer managed encryption is not offered there. The check joins every bucket against the set of Key Protect registrations and reports the buckets whose CRN appears in no registration. Without a customer managed key, the account owner cannot independently revoke access to the data, cannot enforce their own rotation schedule, and cannot produce a cryptographic audit trail separate from the provider. If the storage account is compromised or data must be rendered unreadable quickly, there is no key the owner can disable to achieve that. Regulated workloads frequently require that the tenant retain sole authority over the key protecting their data, and provider-managed encryption cannot satisfy that control. As a remediation, create or select a root key in Key Protect, then recreate the affected bucket with that key assigned as its encryption key, since the encryption key cannot be changed on an existing bucket. Copy the existing objects into the new bucket, verify the Key Protect registration now lists the bucket CRN, and then retire the original bucket.

## Remediation

Manual steps: IBM Cloud Object Storage Bucket, IBM Key Protect Registration - Manual remediation steps: IBM Cloud object storage bucket can be encrypted with Bring your own key (BYOK) only at the time of creation. Please create a bucket with bring your own key encryption along with other required configuration as required using the below URL: https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-tutorial-kp-encrypt-bucket#kp-encrypt-bucket-create Once the new bucket is created, Please transfer existing bucket objects to the new bucket with proper encryption configured using the below URL: https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-region-copy To delete the alerted bucket, please follow the below instructions: Log in to the IBM Cloud Console Click on the 'Navigation Menu' icon and navigate to 'Resource list'. Under the 'Storage' section, select the object storage instance in which the reported bucket resides. For the alerted bucket, select the 'Delete bucket' option from the kebab menu. In the 'Delete Bucket' dialog, select 'Delete bucket'.
