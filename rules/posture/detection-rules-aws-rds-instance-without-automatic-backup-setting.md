# AWS RDS instance without Automatic Backup setting

ID: posture/detection-rules-aws-rds-instance-without-automatic-backup-setting
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS RDS instances lacking automatic backups are susceptible to data loss and potential service disruption. This misconfiguration leaves databases vulnerable to accidental deletion, corruption, or ransomware attacks, hindering business continuity and recovery efforts. The AWS RDS service offers automatic backup functionality, enabling scheduled snapshots of database instances. Disabling this setting eliminates a crucial layer of data protection. Without automated backups, recovery relies on manual processes, which are time-consuming, error-prone, and potentially incomplete, increasing the risk of data loss and prolonged downtime following an incident. The impact of this misconfiguration can range from minor data loss to complete service unavailability, depending on the criticality of the affected database. Regular automated backups are essential for disaster recovery and business continuity. They provide a reliable mechanism for restoring databases to a consistent state, minimizing downtime and data loss in the event of failures or attacks. To mitigate this risk, enable automatic backups for all RDS instances, configuring a suitable backup retention period. Regularly review and test the backup and restore process to ensure its efficacy and identify any potential issues. Additionally, consider implementing a robust disaster recovery plan that incorporates these automated backups as a key recovery component.

## Response

Manual steps: RDS Database Instance - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to 'Aurora abd RDS' console. In the navigation pane, choose 'Databases', and then choose the DB instance is reported. Choose 'Modify'. Expand to 'Additional configuration', and In 'Backup' section, For 'Backup retention period', choose a positive nonzero value. Choose 'Start Time' and 'Duration' in 'Backup window' which is the daily time range (in UTC) during which automated backups created Click on 'Continue' Under 'Schedule modifications', select 'When to apply modifications' and click on 'Modify DB Instance' to save your changes.
