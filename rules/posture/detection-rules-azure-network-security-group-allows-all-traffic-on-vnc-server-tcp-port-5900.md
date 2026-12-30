# Azure Network Security Group allows all traffic on VNC Server (TCP Port 5900)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-vnc-server-tcp-port-5900
Severity: Medium
Type: Detection
MITRE: T1133 (T1133) (T1133)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting all inbound traffic on TCP port 5900, used by VNC servers, present a significant security risk. VNC servers provide remote desktop access to Virtual Machines. An NSG rule allowing unrestricted inbound access on port 5900 exposes the Virtual Machine to unauthorized connections from untrusted IPs. Attackers can leverage this misconfiguration to gain unauthorized access, potentially leading to data breaches, lateral movement within the cloud environment, and complete compromise of the Virtual Machine. The impact of this misconfiguration includes sensitive data exposure, unauthorized access to Virtual Machines, and potential disruption of services. Restricting access to only known and trusted IPs mitigates the risk of unauthorized access and improves the overall security posture. To remediate this, configure the NSG to only allow inbound traffic on TCP port 5900 from explicitly defined, trusted IP addresses. Regularly review and update the allowed IP list to maintain a strong security posture. Consider using a jump box or bastion host for secure remote access instead of directly exposing the VNC server.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
