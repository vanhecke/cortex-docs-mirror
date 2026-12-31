# AWS Connect instance not configured with contact flow logs
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_CONNECT_INSTANCE
Clouds: AWS
FID: 60001509
FType: AWS connect instance not configured with contact flow logs
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-connect-instance-not-configured-with-contact-flow-logs

## Description

AWS Connect instances lacking of contact flow logging hinders operational visibility and incident response capabilities, preventing effective monitoring of customer interaction flows. Connect instances provide a cloud-based contact center service. When 'CONTACTFLOW_LOGS' are not enabled, execution details of customer interactions, such as steps, conditions, and errors, are not recorded in real-time. This misconfiguration creates a blind spot, making it difficult to detect anomalous activities, identify potential data breaches, or troubleshoot issues within contact flows. Without these logs, an attacker could potentially manipulate or exploit interaction flows undetected, leading to unauthorized data access or service disruption. The misconfiguration of disabled contact flow logs can lead to severe impacts, including compromised data integrity, inability to conduct forensic investigations, and non-compliance with regulatory requirements. Critical operational insights are lost, making it challenging to optimize customer experiences or identify performance bottlenecks. Enabling these logs ensures a detailed audit trail, which is essential for maintaining a secure and resilient contact center environment. To mitigate this risk, ensure all Connect instances have 'CONTACTFLOW_LOGS' explicitly enabled. Configure logging to a centralized log management solution, allowing for comprehensive analysis and alert generation. Regularly review log retention policies to align with compliance standards and incident response protocols. Implement automated checks to verify the continuous enablement of contact flow logging across all contact center deployments.

## Remediation

Manual steps: Amazon Connect Instance - Manual remediation steps: To enable logging for AWS Connect instance, perform the following actions: Sign into AWS console and Open the Amazon Connect console at https://console.aws.amazon.com/connect/. On the instances page, choose the instance alias that is reported. In the navigation pane, choose 'Flows'. Navigate to the Flow logs section and select 'Enable Flow logs' and choose 'Save'. Note: Logs are generated only for flows that include a 'Set logging behavior block' with logging set to enabled.
