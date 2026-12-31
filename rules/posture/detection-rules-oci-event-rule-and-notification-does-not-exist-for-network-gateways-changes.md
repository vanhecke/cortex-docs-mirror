# OCI Event Rule and Notification does not exist for network gateways changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_COMPARTMENT
Clouds: OCI
FID: 60000471
FType: OCI Event Rule and Notification does not exist for network gateways changes
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-event-rule-and-notification-does-not-exist-for-network-gateways-changes

## Description

Network gateways in Oracle Cloud Infrastructure (OCI) lacking event rules and notifications represent a significant security risk. Without these, unauthorized modifications to network gateways go undetected, potentially leading to breaches. OCI Network Gateways control network traffic flow. A misconfiguration, such as unauthorized rule changes or unintended deletion, can expose internal systems to external threats. Untrusted actors could exploit this lack of monitoring to gain unauthorized network access or disrupt services. This lack of visibility significantly hampers incident response capabilities. The impact of this misconfiguration ranges from data breaches and service disruptions to complete network compromise. Implementing event rules and notifications ensures that any changes to network gateway configurations are immediately logged and reported, allowing for timely intervention and preventing potential exploits. Real-time monitoring is critical for maintaining network security. To mitigate this risk, create OCI Event Rules and Notifications specifically for network gateway changes. Configure these rules to trigger alerts upon any modification, including creation, deletion, or updates to gateway configurations. Ensure these alerts are routed to appropriate security teams for prompt investigation and remediation. Regularly review and update these rules to reflect evolving security needs.

## Remediation

Manual steps: OCI Compartment - Manual remediation steps: Login to the OCI Console Type the Event into the Search box at the top of the Console. Click the Event Service from the Services submenu Select the compartment that should host the rule Click Create Rule Provide a Display Name and Description Create a Rule Condition by selecting Networking in the Service Name Drop-down and selecting DRG - Create, DRG - Delete, DRG - Update, DRG Attachment - Create, DRG Attachment - Delete, DRG Attachment - Update, Internet Gateway - Create, Internet Gateway - Delete, Internet Gateway - Update, Internet Gateway - Change Compartment, Local Peering Gateway - Create, Local Peering Gateway - Delete, Local Peering Gateway - Update, Local Peering Gateway - Change Compartment, NAT Gateway - Create, NAT Gateway - Delete, NAT Gateway - Update, NAT Gateway - Change Compartment, Service Gateway - Create, Service Gateway - Delete Begin, Service Gateway - Delete End, Service Gateway - Update, Service Gateway - Attach Service, Service Gateway - Detach Service, Service Gateway - Change Compartment In the Actions section select Notifications as Action Type Select the Compartment that hosts the Topic to be used. Select the Topic to be used Optionally add Tags to the Rule Click Create Rule
