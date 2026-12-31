# GCP PostgreSQL instance database flag log_statement is not set appropriately
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000582
FType: GCP PostgreSQL instance database flag log_statement is not set appropriately
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-statement-is-not-set-appropriately

## Description

GCP PostgreSQL instances with Inadequate logging configuration allows attackers to evade detection and compromise sensitive data. The 'log_statement' flag controls the level of detail logged for database operations. Incorrect settings, such as omitting logging altogether or logging insufficient detail, hinder security monitoring and incident response capabilities. The GCP PostgreSQL 'log_statement' flag dictates which database statements are logged. Insufficient logging prevents effective auditing and detection of malicious activities. Attackers can exploit this misconfiguration to execute unauthorized commands or data exfiltration undetected. This leaves your organization vulnerable to data breaches and regulatory non-compliance. A misconfigured 'log_statement' flag leads to incomplete audit trails, hindering security investigations and incident response. This lack of visibility makes it difficult to detect and respond to security incidents promptly, potentially leading to significant data loss and reputational damage. Implementing robust logging practices is crucial for maintaining data integrity and compliance. To mitigate this risk, set the 'log_statement' flag to an appropriate value such as 'ddl' or 'mod', depending on your organization's logging requirements. Regularly review and update your logging configuration to ensure it aligns with evolving security needs and best practices. Ensure proper monitoring and alerting are in place to detect any anomalies or unusual database activities.

## Remediation

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Log in to GCP console Navigate SQL Instances page Click on reported PostgreSQL instance Click EDIT If the flag has not been set on the instance, Under 'Customize your instance', click on 'ADD FLAG' in 'Flags' section, choose the flag 'log_statement' from the drop-down menu and set the value as ddl or mod OR If the flag has been set to other than ddl or mod, Under 'Customize your instance', In 'Flags' section choose the flag 'log_statement' and set the value as ddl or mod Click on 'DONE' and then 'SAVE'
