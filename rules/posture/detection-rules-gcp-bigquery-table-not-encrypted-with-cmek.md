# GCP BigQuery Table not encrypted with CMEK
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_BIGQUERY_TABLE
Clouds: GCP
FID: 60001480
FType: GCP BigQuery Table not encrypted with CMEK
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-bigquery-table-not-encrypted-with-cmek

## Description

GCP BigQuery tables lacking Customer Managed Encryption Keys (CMEK) pose a significant data security risk. BigQuery's encryption at rest feature, using CMEK, protects sensitive data stored in tables. Without CMEK, data is encrypted with Google-managed keys, reducing organizational control over encryption key management. This misconfiguration exposes sensitive data to unauthorized access if Google's infrastructure is compromised. Attackers could potentially gain access to sensitive business information, violating privacy regulations and causing reputational damage. The impact of this misconfiguration includes data breaches leading to regulatory fines, loss of customer trust, and potential legal liabilities. Employing CMEK provides granular control over encryption keys, facilitating key rotation and revocation, thereby minimizing the risk of data exposure following a key compromise. It also strengthens compliance posture with data protection regulations. To mitigate this risk, encrypt all BigQuery tables with CMEK. Regularly rotate CMEK keys to further enhance security. Implement strong access controls for CMEK key management, limiting access to authorized personnel only. Regularly audit BigQuery table encryption settings to identify and remediate any misconfigurations.

## Remediation

Manual steps: Google BigQuery Table - Manual remediation steps: To configure a Customer-managed encryption key (CMEK) for BigQuery Table, use following command for "bq" utility bq cp -f --destination_kms_key <CMEK> <DATASET_ID.TABLE_ID DATASET_ID.TABLE_ID> Please refer to URL mentioned below for more details on how to change table from default encryption to CMEK encryption: https://cloud.google.com/bigquery/docs/customer-managed-encryption#change_to_kms Please refer to URL mentioned below for more details on the bq update command: https://cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_cp
