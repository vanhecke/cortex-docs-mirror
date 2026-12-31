# AWS ElastiCache Redis cluster is not configured with automatic backup
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICACHE_REPLICATION_GROUP
Clouds: AWS
FID: 60000605
FType: AWS ElastiCache Redis cluster is not configured with automatic backup
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticache-redis-cluster-is-not-configured-with-automatic-backup

## Description

Amazon ElastiCache Redis clusters lacking automatic backups are vulnerable to data loss. Disabling automatic backups, indicated by a 'SnapshotRetentionLimit' less than 1, leaves clusters susceptible to data corruption or deletion without recovery options. ElastiCache Redis clusters offer automatic snapshotting for data durability. Disabling this feature removes a critical layer of protection against accidental deletion, malicious attacks, or infrastructure failures. Data loss could result in significant business disruption, financial losses, and reputational damage. The impact of this misconfiguration is the complete loss of data, rendering the Redis cluster unusable. Automatic backups are essential for disaster recovery and business continuity, ensuring data availability even after unexpected incidents. Maintaining a sufficient 'SnapshotRetentionLimit' is vital for data protection. To mitigate this, ensure that 'SnapshotRetentionLimit' is set to a value greater than 0. Regularly review and adjust the retention limit based on recovery point objective (RPO) and recovery time objective (RTO) requirements. Implement monitoring to alert on any changes or unexpected drops in the 'SnapshotRetentionLimit' value.

## Remediation

Manual steps: Amazon ElastiCache Replication Group - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to ElastiCache Dashboard Click on 'Redis OSS caches' under the 'Resources' section Select reported Redis cluster Click on 'Modify' button under 'Action' drop-down In the 'Modify' dialog box, Under the 'Backup' section Select 'Enable automatic backups' Select the 'Backup node ID' that is used as the daily backup source for the cluster, if you use multiple nodes. Select the 'Backup retention period' number of days according to your buissness requirements for which automated backups are retained before they're automatically deleted select the 'Backup start time' and 'Backup duration' according to your requirements Click on 'Preview Changes' Select Yes checkbox under 'Apply Immediately' under 'Schedule modifications' section, to apply the configuration changes immediately. If Apply Immediately is not selected, the changes will be processed during the next maintenance window. Click on 'Modify'
