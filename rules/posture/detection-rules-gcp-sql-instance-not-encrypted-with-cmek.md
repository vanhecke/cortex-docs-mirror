# GCP SQL Instance not encrypted with CMEK
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60001495
FType: GCP SQL Instance not encrypted with CMEK
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-sql-instance-not-encrypted-with-cmek

## Description

Unencrypted Google Cloud SQL instances with CMEK are susceptible to unauthorized data access if compromised. This exposes sensitive data stored within the database to potential breaches. Google Cloud SQL instances offer the option of Customer Managed Encryption Keys (CMEK) for encrypting data at rest. Failing to utilize CMEK leaves the encryption keys managed by Google, reducing organizational control over encryption and key management. An attacker gaining access to the instance could directly access the data. A successful compromise of an unencrypted SQL instance results in data leakage, violating privacy regulations and potentially causing significant reputational damage. CMEK provides granular control over encryption keys, enabling stronger security posture through key rotation and revocation capabilities. This limits the impact of a potential compromise by controlling access to encryption keys. To mitigate this misconfiguration, encrypt all Google Cloud SQL instances using CMEK. Regularly rotate CMEK keys to further enhance security. Implement robust access controls, limiting who can access and manage the encryption keys. Monitor for any unauthorized attempts to access or modify the database.

## Remediation

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: GCP SQL Instance encryption cannot be changed after creation. To make use of CMEK a new SQL Instance can be created. To create a new SQL Instance with CMEK, please follow the steps below: Login to the GCP console Navigate to the 'SQL' service Click 'CREATE INSTANCE' Select the database engine Under 'Customize your instance', expand 'SHOW CONFIGURATION OPTIONS' Expand 'STORAGE' Expand 'ADVANCED ENCRYPTION OPTIONS' Select 'Cloud KMS key' Select the appropriate 'Key type' and then select the required CMEK Configure the rest of the SQL instance as required Click 'CREATE INSTANCE' at the bottom of the page
