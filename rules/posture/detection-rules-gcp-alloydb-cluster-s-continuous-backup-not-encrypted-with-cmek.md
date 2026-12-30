# GCP AlloyDB Cluster's Continuous Backup not encrypted with CMEK

ID: posture/detection-rules-gcp-alloydb-cluster-s-continuous-backup-not-encrypted-with-cmek
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP AlloyDB clusters lacking CMEK encryption for continuous backups expose sensitive data to unauthorized access. AlloyDB's continuous backup feature, enabled by default, creates cluster backups. Without CMEK encryption, these backups are protected by Google-managed keys, reducing organizational control over sensitive data. Attackers gaining access to Google's infrastructure could potentially decrypt and exfiltrate this data. A data breach resulting from this misconfiguration could lead to significant financial losses, regulatory penalties, and reputational damage. Encrypting backups with CMEK ensures only authorized users with access to the customer-managed encryption keys can decrypt and access the data, aligning with data security best practices and minimizing the impact of potential breaches. To mitigate this risk, enable CMEK encryption for all AlloyDB cluster continuous backups. Regularly review and audit CMEK key management practices to ensure ongoing protection. Implement strong access controls to restrict access to the CMEK keys.

## Response

Manual steps: AlloyDB Cluster - Manual remediation steps: In the Google Cloud console, go to the AlloyDB Clusters page Click on a cluster that has reported an instance In the navigation pane, select 'Data protection' page Under 'Continuous backups and recovery policy' section, Click on 'EDIT' at 'Continuous backups & recovery' option In the 'Edit continuous backup settings', under 'Backup Encryption' select 'Cloud KMS key' Select the customer managed key to be used for encryption Click on 'UPDATE'.
