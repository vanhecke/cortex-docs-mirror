# AWS Log metric filter and alarm does not exist for S3 bucket policy changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000391
FType: AWS Log metric filter and alarm does not exist for S3 bucket policy changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-s3-bucket-policy-changes

## Description

Unmonitored changes to S3 bucket policies create a significant security misconfiguration, potentially allowing unauthorized access to sensitive data and increasing the risk of data breaches or data exfiltration. S3 bucket policies define access permissions for objects within a bucket, dictating who can access data and how. A lack of monitoring for modifications to these policies means that malicious or accidental changes granting public or overly permissive access can go undetected. An attacker could exploit this by modifying a bucket policy to expose sensitive information, leading to unauthorized data access or integrity compromise. The impact of unmonitored S3 policy changes includes potential data loss, regulatory non-compliance, and severe reputational damage. Establishing a robust monitoring system for S3 bucket policy modifications provides critical visibility, enabling rapid detection and response to unauthorized or erroneous access rule changes. This helps maintain data confidentiality and integrity, aligning with security best practices. To mitigate this misconfiguration, implement log metric filters and alarms specifically for S3 bucket policy change events. Configure these alerts to trigger immediately upon detection of any modification, ensuring security teams are promptly notified of potential unauthorized access rule changes. This proactive approach helps secure sensitive data stored in S3.

## Remediation

Sign in to AWS Console Navigate to CloudWatch dashboard Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (CloudTrail should be multi trail enabled with all management events captured) and click 'Create Metric Filter' button. In 'Define Logs Metric Filter' page, add 'Filter pattern' value as { ($.eventSource = s3.amazonaws.com) && (($.eventName = PutBucketAcl) || ($.eventName = PutBucketPolicy) || ($.eventName = PutBucketCors) || ($.eventName = PutBucketLifecycle) || ($.eventName = PutBucketReplication) || ($.eventName = DeleteBucketPolicy) || ($.eventName = DeleteBucketCors) || ($.eventName = DeleteBucketLifecycle) || ($.eventName = DeleteBucketReplication)) } and Click on 'Assign Metric' In 'Create Metric Filter and Assign a Metric' page, Choose Filter Name, Metric Details parameter according to your requirement and click on 'Create Filter' Click on 'Create Alarm', In Step 1 specify metric details and conditions details as required and click on 'Next' In Step 2 Select an SNS topic either by creating a new topic or use existing SNS topic/ARN and click on 'Next' In Step 3 Select name and description to alarm and click on 'Next' In Step 4 Preview your data entered and click on 'Create Alarm'
