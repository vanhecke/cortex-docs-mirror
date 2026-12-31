# GCP SQL database instance is not configured with automated backups
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000434
FType: GCP SQL database instance is not configured with automated backups
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-sql-database-instance-is-not-configured-with-automated-backups

## Description

GCP SQL database instances lacking automated backups risk data loss and potential service disruption. These instances are vulnerable to accidental deletion, ransomware attacks, or other unforeseen events that could compromise critical data. GCP SQL database instances rely on automated backups for data protection and recovery. Disabling or neglecting to configure automated backups introduces significant security risks. Without regular backups, data recovery after an incident becomes significantly more difficult or impossible, leading to business disruption and potential financial losses. The impact of this misconfiguration includes complete data loss and extended downtime. Automated backups provide a crucial recovery mechanism, minimizing data loss and recovery time following a security incident or accidental data deletion. Regular backups are essential for business continuity and data protection. To mitigate this misconfiguration, enable automated backups on all GCP SQL database instances. Configure backup schedules appropriate to the data's criticality and recovery requirements.

## Remediation

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Login to GCP Console Navigate to 'SQL' Click on the reported SQL instance From the left menu go to 'Backups' Go to section 'Settings', click on 'EDIT' From the pop-up window 'Edit backups settings' click on 'Automated backups' Provide a time window from the available dropdown Click on 'Save'
