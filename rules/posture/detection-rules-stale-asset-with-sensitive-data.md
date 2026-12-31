# Stale Asset with Sensitive Data
Sev: Low
Type: Detection
Cat: DATA
Module: DSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET; S3_BUCKET
Clouds: AWS; GCP
GenFinding: no
Tactic: TA0009 (TA0009)
Tech: T1005 (T1005)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/stale-asset-with-sensitive-data

## Description

This rule detects sensitive data assets that have not been accessed or modified for an extended period. Stale assets are more likely to be forgotten or overlooked in security audits and can become prime targets for unauthorized access or data breaches.

## Remediation

Manual steps: S3 Bucket - Remove Sensitive Data from the S3 Bucket: Navigate to the Amazon S3 console. Select the bucket {entity}. Review the objects stored in the bucket and identify any sensitive data. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete or redact the sensitive data from the objects. Google Cloud Storage Bucket - Remove Sensitive Data from the Bucket: Navigate to the Google Cloud Storage console. Select the bucket {entity}. Review the objects stored in the bucket and identify any sensitive data. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete or redact the sensitive data from the objects.
