# AWS GuardDuty detector is not enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GUARD_DUTY_DETECTOR
Clouds: AWS
FID: 60000733
FType: AWS GuardDuty detector is not enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-guardduty-detector-is-not-enabled

## Description

AWS GuardDuty detectors not enabled in specific regions pose a significant security risk. Unprotected AWS environments become vulnerable to various threats, including data breaches and unauthorized access. GuardDuty, a security service, analyzes AWS environment data to identify potential threats. A disabled GuardDuty detector prevents threat detection, allowing attackers to exploit misconfigurations or vulnerabilities undetected. This lack of monitoring significantly increases the likelihood of successful attacks and compromises. The impact of this misconfiguration is substantial. Without active threat detection, attackers can easily gain unauthorized access to sensitive data, leading to data breaches, financial losses, and reputational damage. Enabling GuardDuty detectors provides proactive security monitoring, reducing the window of opportunity for attackers and mitigating the risk of successful compromises. To remediate this issue, enable GuardDuty detectors in all relevant AWS regions. Regularly review and update GuardDuty settings to ensure optimal performance and coverage. This proactive approach ensures continuous monitoring and threat detection, enhancing the overall security posture of the AWS environment.

## Remediation

To enable Amazon GuardDuty in the region, Log in to the AWS console. In the console, select the specific region from the region drop-down menu located at the top right corner for which the alert has been generated. Navigate to service 'Amazon Gaurdduty' from the 'Services' Menu. Choose 'Get Started'. Choose 'Enable GuardDuty' to enable on a specific region. To re-enable Amazon GuardDuty after suspending, Log in to the AWS console. In the console, select the specific region from the region drop-down menu located at the top right corner for which the alert has been generated. Navigate to service 'Amazon Gaurdduty' from the 'Services' Menu. In the navigation pane, choose 'Settings'. Choose 'Re-enable GuardDuty' to re-enable on a specific region.
