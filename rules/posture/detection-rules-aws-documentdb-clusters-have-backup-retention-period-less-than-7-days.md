# AWS DocumentDB clusters have backup retention period less than 7 days
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_DOCUMENT_DB_DATABASE_CLUSTER
Clouds: AWS
FID: 60001453
FType: AWS DocumentDB clusters have backup retention period less than 7 days
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-documentdb-clusters-have-backup-retention-period-less-than-7-days

## Description

Insufficient backup retention periods for AWS DocumentDB clusters increase the risk of data loss and hinder recovery from incidents. A retention period shorter than seven days leaves the organization vulnerable to data breaches and compliance violations. DocumentDB's automated backups are crucial for disaster recovery and business continuity. A short retention period significantly reduces the window for restoring data following a security incident or accidental deletion. Attackers could exploit this misconfiguration to permanently delete data, making recovery impossible within a reasonable timeframe. The impact of this misconfiguration is substantial data loss, potentially leading to significant financial losses, reputational damage, and regulatory penalties for non-compliance. Maintaining a minimum seven-day retention period ensures sufficient time for recovery and forensic analysis following a security event. To mitigate this risk, configure all AWS DocumentDB clusters with a backup retention period of at least seven days, or a longer duration as dictated by regulatory requirements or business needs. Regularly review and audit these settings to ensure compliance and prevent accidental modification.

## Remediation

Manual steps: Amazon DocumentDB Database Cluster - Manual remediation steps: To modify an Amazon DocumentDB cluster's backup retention period: Sign in to the AWS Management Console. In the console, select the specific region from the region dropdown in the top right corner where the alert is generated. Navigate to the Amazon DocumentDB console by either searching for 'Amazon DocumentDB' in the AWS services search bar or directly accessing the Amazon DocumentDB service. In the navigation pane, choose 'Clusters' and select the cluster name that is reported. Click 'Actions' in the right corner, and then select 'Modify' from the drop-down menu. On the Modify cluster page, under the 'Backup' section, select the desired backup retention period in days from the 'Backup retention period' drop-down menu based on your business or compliance requirements. Click 'Continue' to review a summary of your changes. Choose either 'Apply during the next scheduled maintenance window' or 'Apply immediately' based on your scheduling preference for modifications. Click on 'Modify Cluster' to implement the changes.
