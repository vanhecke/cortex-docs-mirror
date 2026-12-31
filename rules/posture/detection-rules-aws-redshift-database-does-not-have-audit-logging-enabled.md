# AWS Redshift database does not have audit logging enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: REDSHIFT_CLUSTER
Clouds: AWS
FID: 60000041
FType: AWS Redshift database does not have audit logging enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-redshift-database-does-not-have-audit-logging-enabled

## Description

Amazon Redshift clusters lacking audit logging pose a significant security risk, leaving database activities untracked and hindering incident response and compliance efforts. This misconfiguration prevents the recording of crucial database actions, such as user logins, data modifications, and schema changes. Amazon Redshift's audit logging feature writes detailed activity logs to an Amazon S3 bucket. Disabling this crucial security control leaves organizations vulnerable to data breaches, unauthorized access, and insider threats. Without a record of database events, identifying malicious activity or determining the root cause of security incidents becomes extremely difficult, potentially leading to significant data loss or regulatory non-compliance. The impact of this misconfiguration includes a lack of visibility into database activities, making it challenging to detect and respond to threats promptly. This lack of auditing can hinder compliance audits and investigations. Enabling audit logging provides a comprehensive record of database events, crucial for security monitoring, forensics, and meeting regulatory requirements. To mitigate this risk, enable audit logging on all Amazon Redshift clusters. Configure an appropriate Amazon S3 bucket for log storage and establish a mechanism for regularly reviewing the logs. Consider implementing automated alerts for suspicious activity detected within the logs to enhance threat detection capabilities.

## Remediation

Manual steps: Redshift Cluster - Manual remediation steps: Login to AWS Console. Goto Amazon Redshift service On left navigation panel, click on Clusters Click on the reported cluster Click on Database tab and choose 'Configure Audit Logging' On Enable Audit Logging, choose 'Yes' Create a new s3 bucket or use an existing bucket click Save
