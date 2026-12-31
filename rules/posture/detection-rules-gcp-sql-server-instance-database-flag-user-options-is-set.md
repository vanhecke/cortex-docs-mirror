# GCP SQL server instance database flag user options is set
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000578
FType: GCP SQL server instance database flag user options is set
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-sql-server-instance-database-flag-user-options-is-set

## Description

Misconfigured 'user options' database flag on GCP SQL Server instances establishes global query processing defaults, potentially exposing the system to security risks by allowing users to override secure settings. The 'user options' database flag specifies global defaults for all users regarding query processing options during a session. Its misconfiguration allows database users to override these defaults using SET statements. This can enable them to disable security features, alter query behavior, or inject commands, potentially bypassing intended controls and facilitating unauthorized actions or data manipulation within the database by an attacker. The impact of this misconfiguration includes potential data breaches, unauthorized data modification, denial of service, or privilege escalation, thereby compromising data integrity, confidentiality, and availability. Not configuring this flag ensures all database sessions adhere to centrally managed, secure policies, preventing individual users from introducing insecure configurations that could be exploited. To mitigate this misconfiguration, ensure the 'user options' database flag for all GCP SQL Server instances remains unset or disabled. This prevents the establishment of potentially insecure global query processing defaults.

## Remediation

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Log in to the GCP console Navigate SQL Instances page Click on the reported SQL server instance Click on EDIT If the flag has not been set on the instance, Under 'Customize your instance' section, go to 'Flags and parameters', go to the flag 'user options' and click on delete icon Click on SAVE If 'Changes requires restart' pop-up appears, click on 'SAVE AND RESTART'
