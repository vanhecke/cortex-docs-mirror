# OCI Event Rule and Notification does not exist for IAM group changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_COMPARTMENT
Clouds: OCI
FID: 60000464
FType: OCI Event Rule and Notification does not exist for IAM group changes
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-event-rule-and-notification-does-not-exist-for-iam-group-changes

## Description

Oracle Cloud Infrastructure (OCI) IAM groups lacking event rules and notifications present a significant security risk. Unauthorized modifications to group memberships could go undetected, potentially leading to privilege escalation and data breaches. The OCI IAM service manages user access and permissions. Without event rules and notifications configured for IAM group changes, security teams lack visibility into modifications. This lack of monitoring allows attackers to stealthily add malicious users to groups with elevated privileges, enabling them to compromise resources and data without triggering alerts. A successful compromise resulting from this misconfiguration can lead to data exfiltration, unauthorized access to sensitive systems, and service disruption. Implementing robust monitoring ensures timely detection of unauthorized changes, limiting the impact of potential attacks and maintaining the integrity of the cloud environment. Proactive monitoring enables swift remediation efforts, minimizing the blast radius of any compromise. To mitigate this risk, create OCI event rules and notifications specifically for IAM group membership changes. Configure these rules to trigger alerts when groups are modified, providing immediate visibility into all changes. Ensure that these alerts are routed to the appropriate security teams for immediate review and response. Regularly review and update these rules to maintain their effectiveness.

## Remediation

Manual steps: OCI Compartment - Manual remediation steps: Login to the OCI Console Type the Event into the Search box at the top of the Console. Click the Event Service from the Services submenu Select the compartment that should host the rule Click Create Rule Provide a Display Name and Description Create a Rule Condition by selecting Identity in the Service Name Drop-down and selecting Group - Create, Group - Delete and Group - Update In the Actions section select Notifications as Action Type Select the Compartment that hosts the Topic to be used. Select the Topic to be used Optionally add Tags to the Rule Click Create Rule
