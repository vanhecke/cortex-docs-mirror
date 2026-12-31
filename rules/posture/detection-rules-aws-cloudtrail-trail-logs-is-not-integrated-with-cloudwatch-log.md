# AWS CloudTrail trail logs is not integrated with CloudWatch Log
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDTRAIL_TRAIL
Clouds: AWS
FID: 60000046
FType: AWS CloudTrail trail logs is not integrated with CloudWatch Log
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudtrail-trail-logs-is-not-integrated-with-cloudwatch-log

## Description

AWS CloudTrail trails lacking CloudWatch Logs integration pose a significant security risk, hindering comprehensive monitoring and incident response capabilities. CloudTrail logs record API calls made within an AWS environment. Integrating these logs with CloudWatch Logs enables centralized logging, facilitating real-time monitoring and analysis. Without this integration, detecting malicious activity or misconfigurations becomes significantly more difficult, increasing the likelihood of successful attacks and data breaches. Attackers could exploit this lack of visibility to maintain persistence or exfiltrate data undetected. The impact of this misconfiguration is reduced visibility into account activity, leading to delayed detection of security incidents and compromised resources. Real-time monitoring and alerting are severely limited, increasing the potential for significant data loss, financial damage, and reputational harm. Centralized logging in CloudWatch is crucial for effective security monitoring and incident response. To mitigate this risk, ensure all CloudTrail trails are configured to deliver logs to CloudWatch Logs. Regularly review CloudTrail configurations and CloudWatch log groups to verify proper integration. Implement alerts based on CloudWatch Logs metrics to promptly identify and respond to suspicious activity. This proactive approach enhances security posture and minimizes the impact of potential breaches.

## Remediation

Manual steps: CloudTrail Trail - Manual remediation steps: Login to the AWS Admin Console and access the CloudTrail service. Click on the Trails in the left hand menu. Click on the identified CloudTrail and navigate to the 'CloudWatch Logs' section. Click on 'Configure' tab and provide required Provide a log group name in field 'New or existing log group' Click on 'Continue' In the next page from 'IAM role' dropdown select an IAM role with required access or select the 'Create a new IAM role' Click on 'Allow'
