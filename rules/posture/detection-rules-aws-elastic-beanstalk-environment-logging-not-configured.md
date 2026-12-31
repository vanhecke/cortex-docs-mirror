# AWS Elastic Beanstalk environment logging not configured
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_ELASTIC_BEANSTALK_ENVIRONMENT
Clouds: AWS
FID: 60000879
FType: AWS Elastic Beanstalk environment logging not configured
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-beanstalk-environment-logging-not-configured

## Description

AWS Elastic Beanstalk environments lacking CloudWatch Logs configuration pose a significant security risk. This misconfiguration prevents the collection of crucial application logs, hindering threat detection and incident response. Elastic Beanstalk environments rely on CloudWatch Logs for comprehensive logging of application activity. Without this configuration, security events and errors go undetected, potentially allowing attackers to exploit vulnerabilities or compromise the environment unnoticed. This lack of visibility significantly increases the attack surface and response time to incidents. The impact of this misconfiguration includes delayed incident response, difficulty in identifying and remediating security issues, and increased exposure to breaches. Proactive logging provides essential context for security monitoring and allows for timely mitigation of threats. Continuous logging is a critical security best practice. To mitigate this, configure all Elastic Beanstalk environments to send logs to CloudWatch Logs. Regularly review the logs for suspicious activity. Implement alerting mechanisms to notify security teams of critical events. Ensure proper access control to CloudWatch Logs to prevent unauthorized access.

## Remediation

To stream Elastic Beanstalk environment logs to CloudWatch Logs, Sign in to the AWS console. In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Go to 'Elastic Beanstalk' service. In the navigation pane, choose 'Environments', then select the reported environment's name from the list. In the navigation pane, choose Configuration. In the 'Updates, monitoring, and logging' configuration category, choose Edit. Under 'Instance log streaming to CloudWatch Logs', Enable Log streaming by selecting the 'Activated' checkbox. Set 'Retention' to the number of days to save the logs. Select the 'Lifecycle' setting that determines whether the logs are saved after the environment is terminated according to your business requirements. To save the changes choose 'Apply' at the bottom of the page.
