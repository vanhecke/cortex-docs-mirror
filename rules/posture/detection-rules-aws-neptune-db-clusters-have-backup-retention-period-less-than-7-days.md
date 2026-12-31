# AWS Neptune DB clusters have backup retention period less than 7 days
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_NEPTUNE_DATABASE_CLUSTER
Clouds: AWS
FID: 60001454
FType: AWS Neptune DB clusters have backup retention period less than 7 days
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-neptune-db-clusters-have-backup-retention-period-less-than-7-days

## Description

Amazon Neptune DB clusters with backup retention periods shorter than 7 days pose a significant data loss risk. Insufficient backup retention hinders recovery from security incidents or operational failures, potentially leading to business disruption and compliance violations. Neptune DB's automated backups safeguard against data loss. A short retention period increases the risk of irretrievable data loss following a compromise or accidental deletion. Attackers could exploit data loss to hinder recovery efforts or cause lasting damage. Failure to maintain adequate backups violates many regulatory compliance standards. Data loss from inadequate backups results in service disruption, financial losses, and reputational damage. Maintaining at least a 7-day retention period (or longer, as determined by business and regulatory requirements) ensures data recovery capabilities and minimizes the impact of incidents. This best practice aligns with industry standards and reduces overall risk. To mitigate this misconfiguration, configure all Neptune DB clusters to retain backups for a minimum of 7 days. Regularly review and adjust the retention period based on organizational requirements and compliance mandates.

## Remediation

Manual steps: Amazon Neptune Database Cluster - Manual remediation steps: To modify an Amazon Neptune DB cluster's backup retention period, perform the following actions: Sign in to the AWS Management Console Select the region from the dropdown in the top right corner where the alert is generated In the Navigation Panel on the left, under 'Database', select 'Neptune' Under 'Databases', select 'Clusters' and choose the reported cluster name Click 'Modify' from the top right corner Under the 'Additional settings' section, Click the 'Show more' dropdown Select the desired backup retention period in days from the 'Backup retention period' drop-down menu based on your business or compliance requirements Click 'Next' to review the summary of your changes Choose either 'Apply during the next scheduled maintenance window' or 'Apply immediately' based on your scheduling preference Click on 'Submit' to implement the changes
