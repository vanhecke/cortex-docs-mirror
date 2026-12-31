# GCP MySQL instance with local_infile database flag is not disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000416
FType: GCP MySQL instance with local_infile database flag is not disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-mysql-instance-with-local-infile-database-flag-is-not-disabled

## Description

MySQL instances with the 'local_infile' flag enabled are susceptible to data exfiltration attacks. Enabling this flag allows clients to load data from local files, bypassing security controls and potentially compromising sensitive data. The 'local_infile' flag in Google Cloud Platform (GCP) MySQL instances controls whether clients can load data from local files using 'LOAD DATA LOCAL INFILE'. Leaving this flag enabled presents a significant security risk. Attackers could exploit this misconfiguration to upload malicious files or extract sensitive data from the database. A compromised database could lead to data breaches, regulatory fines, and reputational damage. Disabling 'local_infile' ensures that only data explicitly provided to the database is processed, mitigating the risk of unauthorized data loading and exfiltration. To remediate this misconfiguration, disable the 'local_infile' flag for all GCP MySQL instances. Regularly audit database configurations to ensure this setting remains disabled.

## Remediation

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Login to GCP Console Navigate to SQL Select the MySQL instance for which you want to enable the database flag from the list Click 'Edit' NOTE: If the instance is stopped, You need to START instance first to edit the configurations, then Click on EDIT. Go to the 'Flags' section under 'Configuration options' Click 'Add item', choose the flag 'local_infile' from the drop-down menu and set the value to 'Off' OR If 'local_infile' database flag is already set to 'On', from the drop-down menu set the value to 'Off' Click on 'Save'
