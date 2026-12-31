# GCP BigQuery dataset is publicly accessible
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_BIGQUERY_DATASET
Clouds: GCP
FID: 60000427
FType: GCP BigQuery dataset is publicly accessible
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-bigquery-dataset-is-publicly-accessible

## Description

Publicly accessible GCP BigQuery datasets pose a significant data breach risk. Sensitive data within these datasets becomes vulnerable to unauthorized access and exfiltration by malicious actors or accidental exposure to unintended users. BigQuery's access control settings determine dataset visibility. Allowing 'allUsers' or 'allAuthenticatedUsers' access grants broad read permissions, bypassing intended security controls. Attackers could exploit this misconfiguration to download sensitive data, leading to data breaches, regulatory fines, and reputational damage. The impact of this misconfiguration includes unauthorized data access, potential data loss, and violations of data privacy regulations. Restricting access to only authorized users and groups is crucial for data protection and compliance. This ensures only legitimate users can access sensitive information. Remediation involves configuring granular access controls for each BigQuery dataset. Restrict access to specific users or groups using appropriate roles, avoiding 'allUsers' or 'allAuthenticatedUsers'. Regularly audit dataset permissions to identify and remediate any unintended access grants.

## Remediation

Manual steps: Google BigQuery Dataset - Manual remediation steps: Log in to GCP console Navigate to service 'BigQuery'(Left Panel) Under the 'Explorer' section, search for the reported BigQuery dataset and select 'Open' from the kebab menu Click on dropdown 'SHARING' and select 'Permissions' In 'Filter', search for 'allUsers' or 'allAuthenticatedUsers', review each attached role and click the delete icon On the popup 'Remove role from principal?', select the checkbox and click on 'REMOVE'
