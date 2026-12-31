# AWS CloudFront distribution with access logging disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDFRONT_DISTRIBUTION
Clouds: AWS
FID: 60000186
FType: AWS CloudFront distribution with access logging disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudfront-distribution-with-access-logging-disabled

## Description

CloudFront distributions lacking access logging pose a significant security risk by hindering the ability to monitor and analyze user requests, leaving potential threats undetected. CloudFront's access logging feature records detailed information about every request received by a distribution, storing it in a specified S3 bucket. Disabling this crucial security control prevents visibility into potential malicious activities such as data breaches, unauthorized access, or denial-of-service attacks. Without access logs, identifying and responding to security incidents becomes significantly more challenging. The impact of this misconfiguration is a blind spot in security monitoring. Lack of logging data makes it difficult to detect and respond to attacks promptly, potentially leading to data loss, service disruption, and reputational damage. Enabling access logging provides crucial audit trails for compliance, incident response, and security analysis, facilitating faster detection and mitigation of threats. To remediate this misconfiguration, enable access logging for all CloudFront distributions. Configure each distribution to write logs to a designated S3 bucket, ensuring appropriate access controls are in place for the bucket. Regularly review these logs for suspicious activity.

## Remediation

Manual steps: Cloudfront Distribution - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to CloudFront Distributions Dashboard Click on the reported distribution On 'Logging' tab, Click on 'Add' button under 'Access log destinations' section Select 'Amazon S3 (Legacy)' from the drop-down On 'Add Access log destination' page, Select 'Destination S3 bucket' and Click 'Submit'
