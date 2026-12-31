# GCP SQL server instance database flag 3625 (trace flag) is not set to on
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000756
FType: GCP SQL server instance database flag 3625 (trace flag) is not set to on
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-sql-server-instance-database-flag-3625-trace-flag-is-not-set-to-on

## Description

GCP SQL server instances that do not have database flag 3625 (trace flag) enabled risk exposing sensitive information in error messages. This misconfiguration can reveal internal system details to unauthorized users, increasing the attack surface. Ensuring this flag is 'on' is crucial for data protection and minimizing information leakage. The Cloud SQL SQL Server instance database flag 3625 controls the masking of parameter values in specific error messages. When this flag is not set to 'on', error messages returned to users who are not members of the 'sysadmin' fixed server role may contain actual parameter values instead of masked characters like asterisks. This exposure can allow attackers to gain insights into database schema, application logic, or even sensitive data patterns, facilitating further exploitation. The impact of this misconfiguration includes potential information disclosure, which could lead to reconnaissance by malicious actors. Exposed parameters in error messages provide valuable intel for crafting more targeted attacks, such as SQL injection or privilege escalation attempts. Enabling trace flag 3625 aligns with the principle of least privilege for information access, ensuring that sensitive internal details are not unnecessarily disclosed to non-administrative users. To mitigate this risk, ensure that the database flag 3625 (trace flag) for all GCP SQL Server instances is explicitly set to 'on'. Regularly review database configurations to confirm adherence to this setting. Implement automated checks to detect deviations from this best practice and promptly remediate any instances where the flag is found to be 'off' to enhance overall security posture.

## Remediation

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Log in to GCP console Navigate SQL Instances page Click on reported SQL server instance Click on EDIT If the flag has not been set on the instance, Under 'Flags and parameters', click on 'ADD FLAG' in 'New database flag' section, choose the flag '3625' from the drop-down menu and set the value as 'On' OR If the flag has been set to other than on, Under 'Flags and parameters', choose the flag '3625' and set the value as 'On' Click on DONE Click on SAVE
