# Data Flowing to External Location
Sev: High
Type: Detection
Cat: DATA
Module: DSPM
Assets: GOOGLE_BIGQUERY_DATASET; GOOGLE_CLOUD_STORAGE_BUCKET; S3_BUCKET
Clouds: AWS; GCP
GenFinding: no
Tactic: TA0010 (TA0010)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/data-flowing-to-external-location

## Description

This rule detects assets transferring data externally. Programmatic data flows can be configured to exfiltrate data from the organization, risking confidentiality, data sovereignty, and compliance. Exposed data can lead to unauthorized access and breaches. An account is considered external if it is not onboarded by Cortex.

## Remediation

Manual steps: S3 Bucket - Edit the Replication Rule to Prevent External Flow of Data: Navigate to the Amazon S3 console. Select the bucket {entity}. Navigate to the Management tab. Under Replication rules section, select the rule {entity}. Select Edit and change the destination of the rule to a bucket based in {entity}. Click Save Google Cloud Storage Bucket - Create a New Transfer Job to Prevent External Flow of Data: Navigate to the GCP Transfer jobs dashboard. Select the job {entity} to enter its resource page. Delete or the disable the job by clicking DELETE JOB or DISABLE JOB. Create a new job with the relevant settings, and make sure its destination is in the {entity} region. Google BigQuery Dataset - Create a New Transfer Job to Prevent External Flow of Data: Navigate to the GCP Transfer jobs dashboard. Select the job {entity} to enter its resource page. Delete or the disable the job by clicking DELETE JOB or DISABLE JOB. Create a new job with the relevant settings, and make sure its destination is in the {entity} region.
