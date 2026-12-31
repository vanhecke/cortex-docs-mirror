# GCP SQL database is assigned with public IP
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000433
FType: GCP SQL database is assigned with public IP
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-sql-database-is-assigned-with-public-ip

## Description

Publicly accessible Google Cloud SQL databases represent a significant security risk. Exposing databases directly to the internet increases the likelihood of unauthorized access and data breaches. Cloud SQL databases, should not be assigned public IP addresses. Attackers could exploit this misconfiguration to directly access and compromise sensitive data. The impact of this misconfiguration includes data breaches, unauthorized data modification, and potential regulatory fines. Using private IP addresses for Cloud SQL instances significantly reduces the attack surface, improving the overall security posture and protecting sensitive data. To mitigate this risk, ensure all Cloud SQL databases utilize private IP addresses. Leverage Virtual Private Cloud (VPC) networks to route traffic to your databases securely. Regularly review and audit Cloud SQL configurations to promptly identify and remediate any instances with public IP addresses.

## Remediation

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Login to GCP Console Navigate to SQL Click on the reported SQL instance, On overview page, click on 'EDIT' from top menu Under 'Configuration options' Click on 'Connectivity' From dropdown deselect 'Public IP' checkbox Click on 'Save'
