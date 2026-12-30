# Azure Network Security Group allows all traffic on VNC Listener (TCP Port 5500)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-vnc-listener-tcp-port-5500
Severity: Medium
Type: Detection
MITRE: T1133 (T1133) (T1133)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on TCP port 5500, the VNC listener port, pose a significant security risk. Unrestricted access allows unauthorized connections to Virtual Machines, potentially leading to unauthorized access and control. The VNC listener allows remote desktop access to Virtual Machines. An NSG rule permitting all traffic on TCP port 5500 exposes Virtual Machines to attacks from untrusted IPs. Attackers could gain unauthorized access, leading to data breaches, system compromise, or lateral movement within the network. The impact of this misconfiguration includes complete compromise of the Virtual Machine, potential data exfiltration, and disruption of services. Restricting access to known trusted IPs minimizes the attack surface and protects against unauthorized access. Only authorized users and systems should be permitted to connect via VNC. Mitigate this risk by creating restrictive NSG rules allowing only specific, trusted IP addresses to access TCP port 5500. Regularly review and update these rules as needed, revoking access for IPs that are no longer trusted. Consider using alternative, more secure remote management tools when feasible.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
