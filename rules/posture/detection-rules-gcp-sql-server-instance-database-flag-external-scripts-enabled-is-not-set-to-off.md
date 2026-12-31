# GCP SQL server instance database flag external scripts enabled is not set to off
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000580
FType: GCP SQL server instance database flag external scripts enabled is not set to off
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-sql-server-instance-database-flag-external-scripts-enabled-is-not-set-to-off

## Description

Cloud SQL Server instances with the 'external scripts enabled' database flag set to 'on' pose a significant security risk. Enabling this flag allows the execution of external scripts, potentially compromising the database's integrity and confidentiality. The 'external scripts enabled' flag controls whether Cloud SQL Server instances can execute scripts from external sources, such as R libraries. Leaving this flag enabled exposes the database to potential attacks via malicious scripts. An attacker could exploit this misconfiguration to inject harmful code, leading to data breaches, unauthorized data modification, or even complete system compromise. The impact of this misconfiguration includes data loss, unauthorized access, and potential regulatory non-compliance. Maintaining this flag as 'off' ensures that only trusted internal scripts are executed, limiting the attack surface and protecting sensitive data. A strong defense-in-depth strategy necessitates minimizing external script execution. To mitigate this risk, ensure that the 'external scripts enabled' database flag is set to 'off' for all Cloud SQL Server instances. Regularly review and audit instance configurations to detect and address any unintentional changes. Restrict access to the database and implement strong authentication and authorization controls to further enhance security.

## Remediation

Log in to GCP console Navigate SQL Instances page Click on reported SQL server instance Click on EDIT If the flag has not been set on the instance, Under 'Customize your instance' section, go to 'Flags and parameters', click on 'ADD FLAG' in 'New database flag' section, choose the flag 'external scripts enabled' from the drop-down menu and set the value as 'off' OR If the flag has been set to other than off, Under 'Flags and parameters', choose the flag 'external scripts enabled' and set the value as 'off' Click on DONE Click on SAVE If 'Changes requires restart' pop-up appears, click on 'SAVE AND RESTART'
