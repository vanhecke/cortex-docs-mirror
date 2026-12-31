# Training Dataset Contains Sensitive Data and Is Stored in a Public Storage
Sev: High
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: TRAINING_DATASET
Clouds: GCP
GenFinding: no
Tactic: TA0007 (TA0007)
Tech: T1580 (T1580)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/training-dataset-contains-sensitive-data-and-is-stored-in-a-public-storage

## Description

The training dataset, which contains sensitive data is stored in a public storage. This means that anyone has access to the data and can examine its content, leading to sensitive data leakage.

## Remediation

Manual steps: Training Dataset - Revoke public access to storage unit that stores the dataset: Navigate to the {entity} console. Select the bucket {entity}. Remove the public access from the bucket. Training Dataset - Delete the training dataset from the bucket: Navigate to the {entity} console. Select the bucket {entity}. Review the objects stored in the bucket and identify the training dataset {entity}. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete the training dataset from the bucket.
