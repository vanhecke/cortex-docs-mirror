# AWS Route53 public Hosted Zone query logging is not enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ROUTE53_HOSTED_ZONE
Clouds: AWS
FID: 60000960
FType: AWS Route53 public Hosted Zone query logging is not enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-route53-public-hosted-zone-query-logging-is-not-enabled

## Description

AWS Route53 public hosted zones lacking DNS query logging present a significant security risk. This misconfiguration limits visibility into DNS traffic, hindering threat detection and incident response capabilities. Route53's query logging functionality, when enabled, forwards DNS query logs to CloudWatch Logs. Without this, organizations lack crucial insights into DNS activity, making it difficult to identify malicious queries or unauthorized access attempts. Attackers could exploit this lack of visibility to perform reconnaissance, exfiltration, or other malicious activities undetected. The impact of this misconfiguration includes reduced security posture, compromised compliance efforts, and increased difficulty in investigating security incidents. Enabling logging provides essential data for detecting anomalies, identifying potential threats, and complying with security and auditing requirements. Comprehensive logging allows for more effective security monitoring and incident response. To mitigate this risk, enable query logging for all public Route53 hosted zones. Configure CloudWatch Logs to retain these logs appropriately, considering factors such as storage costs and retention policies. Regularly review these logs to detect suspicious activity and ensure the effectiveness of the logging mechanism.

## Remediation

Manual steps: Route53 Hosted Zone - Manual remediation steps: To configure logging for DNS queries for the Hosted zone, perform the following actions: Sign in to the AWS Management Console and open the Route 53 console In the navigation pane, choose 'Hosted zones' Choose the hosted zone that is reported In the Hosted zone details pane, choose 'Configure query logging' Choose an existing log group or create a new log group from the 'Log group' section drop-down Choose 'Permissions - optional' to see a table that shows whether the resource policy matches the CloudWatch log group, and whether Route 53 has permission to publish logs to CloudWatch Choose 'Create'
