# AWS Web Application Firewall (AWS WAF) Classic logging is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_WAF_CLASSIC_WEB_ACL_RESOURCE
Clouds: AWS
FID: 60000718
FType: AWS Web Application Firewall (AWS WAF) Classic logging is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-web-application-firewall-aws-waf-classic-logging-is-disabled

## Description

AWS WAF Classic instances lacking logging functionality represent a significant security risk. Disabling logging prevents crucial insights into web traffic patterns and potential attacks. AWS WAF Classic uses logging to record all inspected web requests. Without enabled logging, security professionals lack the data necessary to investigate suspicious activity, debug rule effectiveness, or understand blocked requests. This deficiency hinders incident response and threat detection, potentially allowing attackers to exploit undetected vulnerabilities and compromise applications. The impact of this misconfiguration is a substantial blind spot in security monitoring. Attackers could successfully exploit weaknesses, bypass security controls, and compromise sensitive data undetected. Enabling logging provides essential audit trails and forensics capabilities, enhancing security posture and enabling proactive threat response. To mitigate this risk, immediately enable logging on all AWS WAF Classic instances. Regularly review and analyze the logs for anomalies and suspicious patterns. Integrate WAF logs with your Security Information and Event Management (SIEM) system for centralized monitoring and threat detection. Consider implementing automated alerts based on significant events logged by the WAF.

## Remediation

To enable logging on your reported WAFs, follow below mentioned URL: https://docs.aws.amazon.com/waf/latest/developerguide/classic-logging.html#logging-management NOTE: No additional cost to enable logging on AWS WAF (minus Kinesis Firehose and any storage cost). For Kinesis Firehose or any storage additional charges refer https://aws.amazon.com/cloudwatch/pricing/
