# AWS Neptune DB cluster does not publish audit logs to CloudWatch Logs
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_NEPTUNE_DATABASE_CLUSTER
Clouds: AWS
FID: 60000894
FType: AWS Neptune DB cluster does not publish audit logs to CloudWatch Logs
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-neptune-db-cluster-does-not-publish-audit-logs-to-cloudwatch-logs

## Description

Amazon Neptune DB clusters lacking CloudWatch Logs integration for audit logs present a significant security risk. Without this integration, crucial database activity logs are not centrally collected, hindering security monitoring and incident response. Neptune DB's audit logging feature tracks database operations. However, logs must be explicitly configured to publish to CloudWatch Logs. Failure to do this prevents centralized logging and analysis, making it difficult to detect malicious activity such as unauthorized access or data breaches. Attackers could exploit this misconfiguration to remain undetected. The impact of this misconfiguration includes a lack of visibility into database activity, hindering threat detection and incident response. Centralized logging in CloudWatch Logs allows for easier security monitoring, analysis of suspicious behavior, and faster incident response. This improves overall security posture and reduces the risk of successful attacks. To mitigate this, ensure all Neptune DB clusters are configured to enable audit logs and publish them to CloudWatch Logs. Regularly review the CloudWatch Logs for suspicious activity. Implement monitoring and alerting to promptly identify any interruptions in log delivery.

## Remediation

Manual steps: Amazon Neptune Database Cluster - Manual remediation steps: To create a custom parameter group if the cluster has only the default parameter group use the following steps: Sign in to the AWS Management Console and open the Amazon Neptune DB console. In the navigation pane, choose 'Parameter groups'. Choose 'Create'. The 'Create cluster parameter group' window appears. In the 'Parameter group family' list, select a 'DB parameter group family'. In the 'Parameter group type', Select 'DB cluster parameter group'. In the 'New cluster parameter group name', enter the name of the new DB cluster parameter group. In the Description box, enter a description for the new DB cluster parameter group. Click 'Create'. To modify the custom DB cluster parameter group to enable query logging, follow the below steps: Sign in to the AWS Management Console and open the Amazon Neptune DB console. In the navigation pane, choose 'Parameter groups'. In the list, choose the above-created parameter group or the reported resource custom parameter group that you want to modify. Change the value of the 'neptune_enable_audit_log' parameter to '1' in the value drop-down and click on tick mark for enabling audit logs. To modify an Amazon Neptune DB Cluster to use the custom parameter group, follow the below steps: Sign in to the AWS Management Console and open the Amazon Neptune DB console. In the navigation pane, choose 'Databases', and then choose the 'DB instance' that you want to modify. Choose the reported cluster that you want to associate your parameter group with. Choose 'Actions', and then choose 'Modify' to modify your cluster. Under 'Additional settings', select the above-created cluster parameter group from the DB parameter group dropdown. Choose 'Continue' and check the summary of modifications. On the confirmation page, review your changes. If they are correct, choose 'Modify cluster' to save your changes. To modify an Amazon Neptune DB cluster for enabling export logs to cloudwatch, follow the below steps: Sign in to the AWS Management Console and open the Amazon Neptune DB console. In the navigation pane, choose 'Databases', and then choose the 'DB instance' that you want to modify. Choose the reported cluster that you want to associate your parameter group with. Choose 'Actions', and then choose 'Modify' to modify your cluster. Scroll down to the Log exports section, and choose 'Enable' for the 'Audit logs'. Choose 'Continue'. Choose 'Modify cluster'.
