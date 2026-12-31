# Data Flowing Out of California
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: AZURE_STORAGE_ACCOUNT; GOOGLE_BIGQUERY_DATASET; GOOGLE_CLOUD_STORAGE_BUCKET; S3_BUCKET
Clouds: AWS; AZURE; GCP
GenFinding: no
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/data-flowing-out-of-california

## Description

This rule detects assets transferring data out of California. The presence of programmatic data flows out of California can violate compliance requirements.

## Remediation

Manual steps: S3 Bucket - Edit the Replication Rule to Keep Data Within California: Navigate to the Amazon S3 console. Select the bucket {entity}. Navigate to the Management tab. Under the Replication rules section, select the rule {entity}. Select Edit and change the destination of the rule to a bucket located in a California region (for example, the source region {entity}). Click Save. Google Cloud Storage Bucket - Create a New Transfer Job to Keep Data Within California: Navigate to the GCP Transfer jobs dashboard. Select the job {entity} to enter its resource page. Delete or disable the job by clicking DELETE JOB or DISABLE JOB. Create a new job with the relevant settings, and make sure its destination is in a California region (for example, the source region {entity}). Google BigQuery Dataset - Create a New Transfer Job to Keep Data Within California: Navigate to the GCP Transfer jobs dashboard. Select the job {entity} to enter its resource page. Delete or disable the job by clicking DELETE JOB or DISABLE JOB. Create a new job with the relevant settings, and make sure its destination is in a California region (for example, the source region {entity}). Azure Storage Account - Edit the Object Replication Policy to Keep Data Within California: Navigate to the Storage accounts page in the Azure portal. Select the storage account {entity}. On the left panel, expand Data management and choose Object replication. Locate the replication policy {entity} and select Delete to remove the flow to the out-of-California destination. If replication is still required, create a new policy whose destination storage account is located in a California region (for example, the source region {entity}).
