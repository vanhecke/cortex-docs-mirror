# OCI Event Rule and Notification does not exist for IAM policy changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_COMPARTMENT
Clouds: OCI
FID: 60000465
FType: OCI Event Rule and Notification does not exist for IAM policy changes
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-event-rule-and-notification-does-not-exist-for-iam-policy-changes

## Description

Unauthorized modifications to Identity and Access Management (IAM) policies can lead to significant security breaches. Malicious actors or compromised accounts could elevate privileges or access sensitive data. Oracle Cloud Infrastructure (OCI) IAM policies govern access control. Lack of an event rule and notification for IAM policy changes prevents timely detection of unauthorized alterations. This misconfiguration allows attackers to make stealthy changes, remaining undetected until the damage is done, potentially resulting in data exfiltration, account takeover, or service disruption. The impact of this misconfiguration includes compromised accounts, data breaches, and unauthorized resource access. Real-time monitoring of IAM policy changes is crucial for maintaining a strong security posture. Immediate detection allows for rapid response and mitigation of potential threats, minimizing the damage caused by unauthorized access. Implement an OCI Event Rule and Notification system specifically configured to trigger alerts for any changes made to IAM policies. Regularly review and update these rules to ensure they remain effective and cover all relevant IAM policy types. Further strengthen security by employing multi-factor authentication and least privilege access principles.

## Remediation

Manual steps: OCI Compartment - Manual remediation steps: Log in to the OCI Console. Open the navigation menu, go to 'Observability & Management', and click on 'Rules' under 'Events Service'. On the Rules page, select the compartment from the 'Compartment' dropdown list on the left side of the page (security best practice is to apply at root compartment). Click 'Create Rule'. Enter a descriptive 'Display Name' and an optional 'Description'. In the 'Rule Conditions' section, configure the following: 'Condition:' Keep the default selection, 'Event Type'. 'Service Name:' Select 'Identity'. 'Event Type:' Select the following event types: 'Policy - Create', 'Policy - Delete', and 'Policy - Update'. In the 'Actions' section, configure the following: 'Action Type:' Select 'Notifications'. 'Notification Compartment:' Select the compartment that contains your desired notification topic. 'Topic:' Select the notification topic that will receive the alerts. (Optional) Add any desired tags to organize the resource. Click 'Create Rule'.
