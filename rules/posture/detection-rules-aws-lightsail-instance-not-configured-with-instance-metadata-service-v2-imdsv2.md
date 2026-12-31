# AWS Lightsail Instance not configured with Instance Metadata Service v2 (IMDSv2)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_LIGHTSAIL_INSTANCE
Clouds: AWS
FID: 60001518
FType: AWS Lightsail Instance not configured with Instance Metadata Service v2 (IMDSv2)
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552.005 (T1552.005)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-lightsail-instance-not-configured-with-instance-metadata-service-v2-imdsv2

## Description

AWS Lightsail instances lacking Instance Metadata Service version 2 (IMDSv2) configuration pose a significant security risk. Instances without IMDSv2 are vulnerable to unauthorized access to sensitive metadata, potentially leading to data breaches or server compromise. The Instance Metadata Service provides metadata about the instance, including details like instance ID, security credentials, and private IP address. Without IMDSv2's session authentication, attackers could exploit misconfigurations or vulnerabilities in other services (like misconfigured firewalls or reverse proxies) to access this sensitive information. This access can facilitate lateral movement within an environment or enable unauthorized actions on the instance. Failure to enforce IMDSv2 exposes the instance to various attack vectors, resulting in data exfiltration, privilege escalation, and complete system compromise. Employing IMDSv2 ensures requests are authenticated, thereby mitigating these risks and protecting sensitive data. To remediate this misconfiguration, explicitly enable IMDSv2 for all AWS Lightsail instances. This can typically be accomplished through the AWS console or CLI, configuring the instance settings. Regularly audit your instances to ensure consistent IMDSv2 implementation across your environment.

## Remediation

Manual steps: Amazon Lightsail Instance - Manual remediation steps: To configure AWS Lightsail instance with IMDSv2, please follow below command : aws lightsail update-instance-metadata-options --instance-name <instanceName> --http-tokens required Please refer to the URL mentioned below for more details on the command: https://docs.aws.amazon.com/cli/latest/reference/lightsail/update-instance-metadata-options.html
