# AWS Network Firewall is not configured with logging configuration
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_NETWORK_FIREWALL
Clouds: AWS
FID: 60001455
FType: AWS Network Firewall is not configured with logging configuration
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-network-firewall-is-not-configured-with-logging-configuration

## Description

AWS Network Firewalls lacking logging configurations present a significant security risk. Without logging, organizations lack crucial visibility into network traffic, hindering threat detection and incident response capabilities. AWS Network Firewall's logging configuration enables detailed record-keeping of network activity, including both allowed and denied traffic. A misconfiguration in this setting leaves the organization blind to malicious activity, potentially allowing unauthorized access, data exfiltration, or denial-of-service attacks to go undetected. Attackers could exploit this lack of monitoring to remain hidden within the network. The impact of this misconfiguration includes compromised security posture, difficulties in meeting compliance requirements, and a significant increase in the Mean Time To Detect (MTTD) and Mean Time To Respond (MTTR) for security incidents. Comprehensive logging is essential for effective security monitoring, threat hunting, and forensic analysis, enabling proactive security management. To mitigate this, ensure that AWS Network Firewall logging is enabled for all instances. Configure logging to send logs to a central log management system for analysis and alerting. Regularly review and audit logs to detect any suspicious activity. Implement a robust security information and event management (SIEM) system to effectively analyze the collected logs.

## Remediation

Manual steps: Amazon Network Firewall - Manual remediation steps: To update a firewall's logging configuration through the console, Perform the following actions: Sign in to the AWS Management Console Select the specific region from the region drop-down in the top right corner, for which the alert is generated Navigate to the VPC Dashboard In the navigation pane, Under 'Network Firewall', choose 'Firewalls' On the Firewalls page, select the reported firewall In the 'Firewall details' tab, under the 'Logging' section, click on 'Edit' Select the Log type as needed for your requirement. You can configure logging for alert and flow logs. Alert - Sends logs for traffic that matches any stateful rule whose action is set to Alert or Drop. For more information about stateful rules and rule groups, see Rule groups in AWS Network Firewall. Flow - Sends logs for all network traffic that the stateless engine forwards to the stateful rules engine. For each selected log type, choose the destination type, then provide the information for the logging destination that you prepared following the guidance in Firewall logging destinations. Choose 'Save' to save your changes and return to the firewall's detail page.
