# AWS RDS retention policy less than 7 days
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_INSTANCE
Clouds: AWS
FID: 60000180
FType: AWS RDS retention policy less than 7 days
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-retention-policy-less-than-7-days

## Description

Amazon RDS instances with backup retention periods less than seven days present a significant data loss risk. Insufficient backup retention hinders recovery from incidents like accidental deletion, ransomware attacks, or system failures. The AWS RDS service allows configuring backup retention policies for database instances. Setting a retention period shorter than seven days severely limits the ability to restore data to a time before a damaging event. Attackers could exploit this misconfiguration to render data recovery impossible, potentially leading to significant data loss and business disruption. A misconfiguration resulting in insufficient backup retention exposes organizations to substantial financial losses, reputational damage, and regulatory non-compliance. Maintaining at least seven days of backups ensures data recoverability in the event of various incidents, minimizing downtime and maintaining business continuity. To mitigate this risk, ensure all RDS instances maintain a backup retention policy of at least seven days. Regularly review and audit backup retention settings across all RDS instances. Implement automated alerts for instances nearing their retention policy expiration and establish a process for promptly addressing any discrepancies.

## Remediation

Manual steps: RDS Database Instance - Manual remediation steps: Configure your RDS backup retention policy to at least 7 days. Go to the AWS console RDS dashboard. In the navigation pane, choose Instances. Select the database instance you wish to configure. Click on 'Modify'. Scroll down to Additional Configuration and set the retention period to at least 7 days under 'Backup retention period'. Click Continue. Under 'Scheduling of modifications' choose 'When to apply modifications' On the confirmation page, Review the changes and Click on 'Modify DB Instance' to save your changes.
