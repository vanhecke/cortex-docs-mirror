# GCP SQL database instance deletion protection is disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60001493
FType: GCP SQL database instance deletion protection is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-sql-database-instance-deletion-protection-is-disabled

## Description

Cloud SQL database instances lacking deletion protection are vulnerable to accidental deletion. This misconfiguration exposes sensitive data and disrupts services. Cloud SQL offers a deletion protection setting for database instances. Disabling this setting removes the safeguard against accidental deletion, potentially leading to data loss and service disruption. An attacker could exploit this misconfiguration to delete critical databases, causing significant operational and reputational damage. The impact of a deleted database instance includes data loss, application downtime, and potential regulatory fines. Enabling deletion protection provides an extra layer of security, requiring explicit confirmation before a database can be deleted, thus preventing accidental or malicious deletion. To mitigate this risk, enable deletion protection on all production Cloud SQL database instances. Regularly review and audit the deletion protection status of all instances to ensure the setting remains enabled. Implement strong access controls to limit who can modify this setting.

## Remediation

Login to the GCP console Navigate to the 'SQL' service Click on the name of the SQL instance on which alert is generated Click 'EDIT' at top Expand 'Data Protection' Check 'Enable deletion protection' Click 'Save' at bottom
