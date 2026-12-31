# OCI Event Rule and Notification does not exist for route tables changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_COMPARTMENT
Clouds: OCI
FID: 60000468
FType: OCI Event Rule and Notification does not exist for route tables changes
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-event-rule-and-notification-does-not-exist-for-route-tables-changes

## Description

Route table changes in Oracle Cloud Infrastructure (OCI) lack event rules and notifications, creating a significant security risk. This absence prevents timely detection of unauthorized modifications to routing configurations. The OCI Route Table service manages network traffic flow within a Virtual Cloud Network (VCN). Without event rules and notifications configured, any alteration to route tables-including the addition of new routes or changes to existing ones-goes unnoticed. Attackers could exploit this to redirect traffic, exfiltrate data, or gain unauthorized access to resources. A misconfiguration of this nature could result in data breaches, service disruptions, and compromised network security. Implementing event rules and notifications enables proactive monitoring and rapid response to suspicious activity, minimizing the impact of unauthorized route table changes. Real-time alerts allow security teams to swiftly investigate and remediate any malicious modifications. To mitigate this risk, establish comprehensive event rules and notifications for all route table changes. Configure these rules to trigger alerts upon any modification, including additions, deletions, or updates to routes. Integrate these alerts with your security information and event management (SIEM) system for centralized monitoring and analysis. Regularly review and update these rules to reflect evolving security needs.

## Remediation

Manual steps: OCI Compartment - Manual remediation steps: Login to the OCI Console Type the Event into the Search box at the top of the Console. Click the Event Service from the Services submenu Select the compartment that should host the rule Click Create Rule Provide a Display Name and Description Create a Rule Condition by selecting Networking in the Service Name Drop-down and selecting Route Table - Change Compartment, Route Table - Create, Route Table - Delete and Route Table - Update In the Actions section select Notifications as Action Type Select the Compartment that hosts the Topic to be used. Select the Topic to be used Optionally add Tags to the Rule Click Create Rule
