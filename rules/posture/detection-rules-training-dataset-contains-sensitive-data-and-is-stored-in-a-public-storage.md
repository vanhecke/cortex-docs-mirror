# Training Dataset Contains Sensitive Data and Is Stored in a Public Storage

ID: posture/detection-rules-training-dataset-contains-sensitive-data-and-is-stored-in-a-public-storage
Severity: High
Type: Detection
MITRE: T1580 (T1580) (T1580)
Tactics: TA0007 (TA0007) (TA0007)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The training dataset, which contains sensitive data is stored in a public storage. This means that anyone has access to the data and can examine its content, leading to sensitive data leakage.

## Response

Manual steps: Training Dataset - Revoke public access to storage unit that stores the dataset: Navigate to the {entity} console. Select the bucket {entity}. Remove the public access from the bucket. Training Dataset - Delete the training dataset from the bucket: Navigate to the {entity} console. Select the bucket {entity}. Review the objects stored in the bucket and identify the training dataset {entity}. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete the training dataset from the bucket.
