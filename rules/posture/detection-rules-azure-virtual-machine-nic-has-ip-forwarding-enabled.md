# Azure Virtual machine NIC has IP forwarding enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_NETWORK_INTERFACE
Clouds: AZURE
FID: 60000506
FType: Azure Virtual machine NIC has IP forwarding enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-machine-nic-has-ip-forwarding-enabled

## Description

Azure Virtual Machines with IP forwarding enabled on their Network Interface Cards (NICs) present a significant security risk. IP forwarding allows the VM to act as a router, potentially exposing internal network resources to untrusted sources. The 'IP forwarding' setting on an Azure Virtual Machine NIC enables the VM to route network traffic. Enabling this without careful planning creates a potential attack vector. An attacker could exploit this misconfiguration to bypass network security controls, pivot within the network, or launch attacks from a seemingly legitimate IP address. A compromised Virtual Machine with IP forwarding enabled could lead to data breaches, network disruptions, and lateral movement within the organization's infrastructure. Disabling IP forwarding unless explicitly required significantly reduces the attack surface and improves network security posture. To mitigate this risk, only enable IP forwarding on Azure Virtual Machine NICs when absolutely necessary. Strictly review and document the justification for each instance. Regularly audit the configuration of all Virtual Machines to ensure IP forwarding remains appropriately configured and only used by trusted entities. Consider using network segmentation and other security controls to further reduce risk.

## Remediation

1.Login to Azure Portal 2.Click on 'All services' on left Navigation 3.Click on 'Network interfaces' under 'Networking' 4.Click on reported resource 5.Click on 'IP configurations' under Settings 6.Select 'Disabled' for 'IP forwarding' 7.Click on 'Save'
