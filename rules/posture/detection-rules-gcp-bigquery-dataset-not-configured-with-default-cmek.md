# GCP BigQuery Dataset not configured with default CMEK

ID: posture/detection-rules-gcp-bigquery-dataset-not-configured-with-default-cmek
Severity: Medium
Type: Detection
MITRE: T1486 (T1486) (T1486)
Tactics: TA0040 (TA0040) (TA0040)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

BigQuery datasets lacking default Customer-Managed Encryption Keys (CMEK) pose a significant data security risk. Unencrypted data is vulnerable to unauthorized access and compromise, violating data privacy regulations and potentially leading to data breaches. The BigQuery service allows for setting a default CMEK for datasets. Without this setting, newly created tables within a dataset may inherit no encryption, leaving sensitive data exposed. Attackers could exploit this misconfiguration to gain unauthorized access to the data, potentially leading to data exfiltration or manipulation. A successful attack exploiting this misconfiguration could result in significant data loss, regulatory fines, reputational damage, and financial losses. Employing default CMEKs ensures data encryption at rest, providing a critical layer of protection against unauthorized access and mitigating the impact of potential breaches. To mitigate this risk, configure a default CMEK for all BigQuery datasets. Regularly audit dataset configurations to ensure compliance and promptly address any datasets lacking default CMEK settings. Implement strong access controls to limit who can modify these settings.

## Response

Manual steps: Google BigQuery Dataset - Manual remediation steps: To configure default Customer-managed encryption key (CMEK), use following command for "bq" utility bq update --default_kms_key=<CMEK> <DATASET_ID> Please refer to URL mentioned below for more details on the bq update command: https://cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_update
