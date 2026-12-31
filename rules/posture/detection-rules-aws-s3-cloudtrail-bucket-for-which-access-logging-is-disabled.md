# AWS S3 CloudTrail bucket for which access logging is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000002
FType: AWS S3 CloudTrail bucket for which access logging is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-cloudtrail-bucket-for-which-access-logging-is-disabled

## Description

AWS S3 CloudTrail buckets lacking access logging pose a significant security risk. Disabling access logging prevents auditing of activities performed on the bucket, hindering incident response and compliance efforts. The CloudTrail bucket stores crucial audit data regarding all AWS account activities. Disabling access logging on this bucket eliminates the ability to track and analyze actions performed within the bucket itself, creating a blind spot for malicious activities such as data exfiltration or unauthorized modifications. Attackers could exploit this misconfiguration to remain undetected. The impact of this misconfiguration includes compromised data integrity and confidentiality, impaired security monitoring, and difficulty in meeting regulatory compliance requirements. Enabling access logging provides a comprehensive audit trail, facilitating security investigations and ensuring accountability for all bucket interactions. To mitigate this, ensure access logging is enabled for all S3 CloudTrail buckets. Regularly review CloudTrail logs for suspicious activity and implement appropriate security monitoring tools to detect unauthorized access attempts. This allows for timely detection and response to potential security breaches.

## Remediation

Manual steps: S3 Bucket - Manual remediation steps: Login to the AWS Console and navigate to the 'S3' service. Click on the the S3 bucket that was reported. Click on the 'Properties' tab. Under the 'Server access logging' section, select 'Enable' option and provide s3 bucket of your choice in the 'Target bucket' Click on 'Save Changes'
