# OCI Event Rule and Notification does not exist for VCN changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_COMPARTMENT
Clouds: OCI
FID: 60000467
FType: OCI Event Rule and Notification does not exist for VCN changes
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-event-rule-and-notification-does-not-exist-for-vcn-changes

## Description

Organizations utilizing Oracle Cloud Infrastructure (OCI) Virtual Cloud Networks (VCNs) face a significant security risk if VCN changes are not monitored through event rules and notifications. Lack of monitoring prevents timely detection of unauthorized modifications, potentially leading to network breaches and data exfiltration. OCI VCNs are fundamental network building blocks. Proper configuration and monitoring of VCN changes are crucial for maintaining network security. Without event rules and notifications configured for VCN alterations, security teams lack visibility into modifications, hindering their ability to detect and respond to malicious activities or accidental misconfigurations. Attackers could exploit this lack of monitoring to alter network configurations for lateral movement or data exfiltration. The impact of this misconfiguration includes delayed detection of unauthorized access, compromised network integrity, and potential data breaches. Maintaining robust monitoring is paramount for ensuring the security and availability of the OCI environment. Proactive detection of VCN changes allows for immediate response, minimizing the impact of any security incidents. To mitigate this, establish comprehensive event rules and notifications for all VCN modifications, including changes to security lists, route tables, and internet gateways. Regularly review these rules and notifications to ensure they remain effective and aligned with evolving security needs. Integrate these alerts into your Security Information and Event Management (SIEM) system for centralized monitoring and analysis.

## Remediation

Manual steps: OCI Compartment - Manual remediation steps: Login to the OCI Console Type the Event into the Search box at the top of the Console. Click the Event Service from the Services submenu Select the compartment that should host the rule Click Create Rule Provide a Display Name and Description Create a Rule Condition by selecting Networking in the Service Name Drop-down and selecting VCN - Create, VCN - Delete and VCN - Update In the Actions section select Notifications as Action Type Select the Compartment that hosts the Topic to be used. Select the Topic to be used Optionally add Tags to the Rule Click Create Rule
