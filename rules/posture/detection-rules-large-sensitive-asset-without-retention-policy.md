# Large Sensitive Asset Without Retention Policy
Sev: Low
Type: Detection
Cat: DATA
Module: DSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET; S3_BUCKET
Clouds: AWS; GCP
GenFinding: no
Tactic: TA0009 (TA0009)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/large-sensitive-asset-without-retention-policy

## Description

This rule detects large sensitive assets that do not have a defined retention policy. Retention policies are critical for managing the lifecycle of sensitive data, reducing data risk over time, and ensuring compliance with data governance requirements.

## Remediation

Manual steps: S3 Bucket - Remove Sensitive Data from the S3 Bucket: Navigate to the Amazon S3 console. Select the bucket {entity}. Review the objects stored in the bucket and identify any sensitive data. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete or redact the sensitive data from the objects. S3 Bucket - Create lifecycle policy on S3 bucket to enforce data deletion: Navigate to the S3 console in AWS. Select the bucket {entity} containing large sensitive data. Go to the Management tab and scroll to Lifecycle rules. Click Create lifecycle rule. Provide a rule name and select the scope. Under Lifecycle rule actions, check Expire current versions of objects and set a retention period (e.g., 30 days). Click Create rule to enforce automatic deletion after the specified time. Google Cloud Storage Bucket - Remove Sensitive Data from the Bucket: Navigate to the Google Cloud Storage console. Select the bucket {entity}. Review the objects stored in the bucket and identify any sensitive data. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete or redact the sensitive data from the objects. Google Cloud Storage Bucket - Set retention policy on GCP Cloud Storage bucket: Navigate to the Cloud Storage console in Google Cloud. Select the bucket {entity} that contains large sensitive data. Go to the Retention & Protection tab. Click Edit and enable Retention policy. Set the desired retention period (e.g., 30 days) to ensure data is deleted after that period. Click Save to apply the policy.
