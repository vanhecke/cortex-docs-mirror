# GCP MySQL instance database flag skip_show_database is not set to on
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000589
FType: GCP MySQL instance database flag skip_show_database is not set to on
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-mysql-instance-database-flag-skip-show-database-is-not-set-to-on

## Description

Improperly configured MySQL instances in GCP allow unauthorized users to enumerate databases using the SHOW DATABASES statement, even without the necessary privileges. The skip_show_database flag in a MySQL instance controls the visibility of database names. When set to OFF (the default), users can execute SHOW DATABASES to list available databases, potentially revealing sensitive information or targets for further attacks. Failure to enable this flag increases the risk of unauthorized database discovery and subsequent data breaches. A misconfiguration exposing database names allows attackers to gain reconnaissance information, potentially leading to targeted attacks against specific databases. Enabling skip_show_database restricts database enumeration, limiting the scope of potential attacks and protecting sensitive data. This is a crucial security hardening step to improve the overall security posture of your GCP MySQL instances. To mitigate this, ensure the skip_show_database flag is set to ON for all GCP MySQL instances. Implement strong access controls and least privilege principles to further restrict unauthorized access to database resources.

## Remediation

Log in to GCP console Navigate SQL Instances page Click on reported MYSQL instance Click on 'EDIT' NOTE: If the instance is stopped, You need to START instance first to edit the configurations, then Click on EDIT. If the flag has not been set on the instance, Under 'Customize your instance', click on 'ADD FLAG' in 'Flags' section, choose the flag 'skip_show_database' from the drop-down menu and set the value as 'on' OR If the flag has been set to off, Under 'Customize your instance', In 'Flags' section choose the flag 'skip_show_database' and set the value as 'on', Click on DONE Click on 'DONE' and then 'SAVE' and if popup window appears, select 'SAVE AND RESTART'
