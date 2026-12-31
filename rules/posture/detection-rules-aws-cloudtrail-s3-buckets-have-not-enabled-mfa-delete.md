# AWS CloudTrail S3 buckets have not enabled MFA Delete
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000217
FType: AWS CloudTrail S3 buckets have not enabled MFA Delete
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1556.006 (T1556.006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudtrail-s3-buckets-have-not-enabled-mfa-delete

## Description

S3 buckets lacking Multi-Factor Authentication (MFA) for CloudTrail log deletion represent a significant security risk. This misconfiguration allows unauthorized deletion of crucial audit logs, hindering incident response and compliance efforts. CloudTrail logs, stored in S3 buckets, provide a comprehensive record of AWS account activity. Disabling MFA for 'Delete' actions on these buckets removes a critical layer of protection. An attacker gaining access could easily delete these logs, covering their tracks and potentially enabling further malicious activity, such as data exfiltration or account takeover. The impact of this misconfiguration is the loss of essential audit data, hindering investigations into security incidents and regulatory compliance audits. MFA for 'Delete' actions ensures that only authorized users with an additional authentication factor can delete CloudTrail logs, significantly reducing the risk of malicious or accidental data loss. This best practice strengthens the integrity of audit trails and improves overall security posture. To mitigate this risk, enable MFA Delete for all S3 buckets storing CloudTrail logs. Regularly review and update IAM policies to restrict 'Delete' permissions on S3 objects to only authorized users and roles. Implement robust monitoring and alerting to detect any unauthorized attempts to delete CloudTrail logs or modify bucket policies.

## Remediation

Manual steps: S3 Bucket - Manual remediation steps: Enable MFA Delete on the bucket(s) you have configured to receive CloudTrail log files. Note: We recommend that you do not configure CloudTrail to write into an S3 bucket that resides in a different AWS account. Additional information on how to do this can be found here: http://docs.aws.amazon.com/AmazonS3/latest/dev/Versioning.html#MultiFactorAuthenticationDelete
