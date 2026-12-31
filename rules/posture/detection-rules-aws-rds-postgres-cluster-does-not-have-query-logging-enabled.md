# AWS RDS Postgres Cluster does not have query logging enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_CLUSTER
Clouds: AWS
FID: 60000627
FType: AWS RDS Postgres Cluster does not have query logging enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-postgres-cluster-does-not-have-query-logging-enabled

## Description

AWS RDS PostgreSQL clusters lacking query logging are susceptible to security breaches and operational issues. Disabling this crucial feature hinders the ability to monitor database activity, identify malicious queries, and troubleshoot performance problems. The RDS PostgreSQL service allows configuring query logging parameters like 'log_statement' and 'log_min_duration_statement'. Without these enabled, attacks such as SQL injection may go undetected, and unauthorized data access might remain unnoticed. Troubleshooting becomes significantly more difficult, leading to extended downtime and increased operational costs. The impact of this misconfiguration includes compromised data integrity, potential data breaches, and difficulty in identifying and responding to security incidents. Enabling query logging provides a detailed audit trail for security monitoring, performance analysis, and regulatory compliance, significantly improving security posture and operational efficiency. To mitigate this risk, ensure 'log_statement' and 'log_min_duration_statement' are appropriately configured for all RDS PostgreSQL clusters. Regularly review the logs for suspicious activity and implement a robust security information and event management (SIEM) system to correlate log data and detect threats effectively.

## Remediation

To modify the custom DB cluster parameter group to enable query logging, follow the below steps: Sign in to the AWS Management Console and open the Amazon RDS console. In the navigation pane, choose 'Parameter groups'. In the list, choose the above-created parameter group that you want to modify. For Parameter group actions, choose 'Edit'. Change the value of the 'log_min_duration_statement parameter' to any value other than -1 you want to modify. Change the value of 'log_statement' according to the requirements. Choose 'Save Changes'. Reboot the primary (writer) DB instance in the cluster to apply the changes to it. Then reboot the reader DB instances to apply the changes to them. Please create a custom parameter group if the cluster has only the default parameter group using the following steps: Sign in to the AWS Management Console and open the Amazon RDS console. In the navigation pane, choose 'Parameter groups'. Choose 'Create parameter group'. The Create parameter group window appears. In the Parameter group family list, select a 'DB parameter group family'. In the Type list, select 'DB cluster parameter group'. In the Group name box, enter the name of the new DB cluster parameter group. In the Description box, enter a description for the new DB cluster parameter group. Choose 'Create'. To modify an RDS cluster to use the custom parameter group, follow the below steps: Sign in to the AWS Management Console and open the Amazon RDS console. In the navigation pane, choose 'Databases', and then choose the 'DB instance' that you want to modify. Choose 'Modify'. The Modify DB instance page appears. Under 'Additional Configuration', select the above-created cluster parameter group from the DB parameter group dropdown. Choose 'Continue' and check the summary of modifications. (Optional) Choose 'Apply immediately' to apply the changes immediately. Choosing this option can cause downtime in some cases. On the confirmation page, review your changes. If they are correct, choose 'Modify DB instance' to save your changes.
