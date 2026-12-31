# Sensitive Data Asset Without Storage Versioning
Sev: Low
Type: Detection
Cat: DATA
Module: DSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET; S3_BUCKET
Clouds: AWS; GCP
GenFinding: no
Tactic: TA0040 (TA0040)
Tech: T1485 (T1485)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-data-asset-without-storage-versioning

## Description

This rule detects assets that lacks versioning, making it vulnerable to accidental or malicious data loss or modification. Storage versioning is a measure that allows for tracking of historical states of stored objects. This measure is used in version control and in combating ransomware risk.

## Remediation

Manual steps: S3 Bucket - Remove Sensitive Data from the S3 Bucket: Navigate to the Amazon S3 console. Select the bucket {entity}. Review the objects stored in the bucket and identify any sensitive data. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete or redact the sensitive data from the objects. If versioning is enabled, delete previous versions of the objects containing sensitive data. S3 Bucket - Enable Versioning for the S3 Bucket: Navigate to the Amazon S3 console. Select the bucket {entity}. Under the Properties tab, select Edit in the Bucket Versioning section. Change the Bucket Versioning setting to Enabled and proceed with Save changes. Google Cloud Storage Bucket - Remove Sensitive Data from the Bucket: Navigate to the Google Cloud Storage console. Select the bucket {entity}. Review the objects stored in the bucket and identify any sensitive data. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete or redact the sensitive data from the objects. Google Cloud Storage Bucket - Enable Versioning for the Cloud Storage Bucket: Navigate to the Cloud Storage section in the Google Cloud Console. Select the bucket {entity}. Click on the Configuration tab. Scroll down to the Object versioning section and click Edit. Set Object versioning to Enabled and click Save.
