# OCI Event Rule and Notification does not exist for Network Security Groups changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_COMPARTMENT
Clouds: OCI
FID: 60000470
FType: OCI Event Rule and Notification does not exist for Network Security Groups changes
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-event-rule-and-notification-does-not-exist-for-network-security-groups-changes

## Description

Network Security Groups (NSGs) in Oracle Cloud Infrastructure (OCI) lacking event rules and notifications represent a significant security risk. This misconfiguration prevents timely detection of unauthorized NSG changes, hindering incident response and potentially leading to network breaches. OCI NSGs control network traffic to and from Virtual Machines and other resources. Without event rules and notifications configured to monitor NSG modifications, malicious actors could alter NSG rules to gain unauthorized network access or exfiltrate data undetected. This lack of visibility leaves the environment vulnerable to various attacks, including lateral movement and data breaches. The impact of this misconfiguration could be severe, ranging from data loss and service disruption to complete system compromise. Real-time monitoring of NSG changes is critical for maintaining network security posture and ensuring rapid response to suspicious activity. Implementing proper alerting allows for prompt remediation, minimizing the window of opportunity for attackers. To mitigate this risk, create OCI event rules and notifications specifically for NSG modifications. Configure these rules to trigger alerts upon any change to NSG rules, including additions, deletions, or modifications. Forward these alerts to a centralized Security Information and Event Management (SIEM) system for comprehensive monitoring and analysis. Regularly review and update these rules to ensure they remain effective.

## Remediation

Manual steps: OCI Compartment - Manual remediation steps: Login to the OCI Console Type the Event into the Search box at the top of the Console. Click the Event Service from the Services submenu Select the compartment that should host the rule Click Create Rule Provide a Display Name and Description Create a Rule Condition by selecting Networking in the Service Name Drop-down and selecting Network Security Group - Change Compartment, Network Security Group - Create, Network Security Group - Delete and Network Security Group - Update In the Actions section select Notifications as Action Type Select the Compartment that hosts the Topic to be used. Select the Topic to be used Optionally add Tags to the Rule Click Create Rule
