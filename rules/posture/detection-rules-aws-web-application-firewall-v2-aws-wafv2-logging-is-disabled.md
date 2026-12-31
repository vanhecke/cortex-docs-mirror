# AWS Web Application Firewall v2 (AWS WAFv2) logging is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_WAF_V2_WEB_ACL_RESOURCE
Clouds: AWS
FID: 60000717
FType: AWS Web Application Firewall v2 (AWS WAFv2) logging is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-web-application-firewall-v2-aws-wafv2-logging-is-disabled

## Description

AWS Web Application Firewall v2 (WAFv2) instances lacking logging functionality represent a significant security risk. Disabling logging prevents the recording of web requests inspected by WAFv2, hindering incident response and threat detection capabilities. WAFv2 logging captures all inspected web requests, providing crucial data for debugging, forensics, and understanding rule triggers and blocked requests. Without logging, identifying attack vectors, analyzing malicious activity, and performing effective security monitoring becomes extremely difficult, potentially leading to undetected breaches and compromised systems. The impact of this misconfiguration is a lack of visibility into WAFv2 activity, resulting in delayed incident response and an increased risk of successful attacks. Comprehensive logging provides essential context for security analysis and allows for proactive threat mitigation. Enabling logging facilitates integration with SIEM systems for centralized security monitoring and improved threat detection. To mitigate this, ensure WAFv2 logging is enabled for all instances. Configure log delivery to a secure and monitored location, such as an S3 bucket or a SIEM system. Regularly review logs to identify suspicious activity and adapt security controls as needed. Properly configuring and monitoring WAFv2 logs is crucial for maintaining a robust security posture.

## Remediation

To enable logging on your reported WAFv2s, follow below mentioned URL: https://docs.aws.amazon.com/waf/latest/developerguide/logging.html#logging-management NOTE: No additional cost to enable logging on AWS WAFv2 (minus Kinesis Firehose and any storage cost). For Kinesis Firehose or any storage additional charges refer https://aws.amazon.com/cloudwatch/pricing/
