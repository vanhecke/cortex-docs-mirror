# Azure virtual network peer is disconnected
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_VIRTUAL_NETWORK
Clouds: AZURE
FID: 60000213
FType: Azure virtual network peer is disconnected
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-network-peer-is-disconnected

## Description

Azure virtual network peering misconfiguration exposes resources to unauthorized access. A disconnected peer, creates a security risk by disrupting network connectivity and potentially isolating resources, hindering proper security controls and monitoring. Virtual network peering connects two Azure Virtual Networks, enabling direct communication between resources. If a peering connection is unexpectedly disconnected due to a misconfiguration in either network's settings, critical network segmentation and security controls are bypassed. This allows attackers to exploit unexpected network paths or gain unauthorized access to resources that should be isolated. The impact of a disconnected peer includes disrupted application functionality, data breaches, and compromised security posture. Maintaining connected peers is crucial for ensuring network integrity, micro-segmentation, and consistent security policy enforcement across interconnected virtual networks. Disconnected peers hinder the effectiveness of network security tools and monitoring capabilities. To mitigate this misconfiguration, regularly review and validate virtual network peering configurations. Ensure that both peered networks maintain the peering connection. Implement automated checks and alerts for changes in peering status. Utilize network monitoring tools to detect and promptly address any disconnections.

## Remediation

Manual steps: Azure Virtual Network - Manual remediation steps: To reconnect the virtual network peers, you need to delete the 'Disconnected' peering connection and re-configure the peering connection. To re-configure the peering connection: Log in to the Azure Portal. Select 'Virtual Networks', and select the virtual network on which has 'Disconnected' peering. Select 'Peerings'. Delete the peering with 'Disconnected' status. Select 'Add' to re-initiate the peering configuration. Specify the 'Name' and target 'Virtual Network'. Select 'OK' Verify that peering state is 'Initiated'. Repeat step 5-7 on the target/other vnet. Verify that the peering state is 'Connected'
