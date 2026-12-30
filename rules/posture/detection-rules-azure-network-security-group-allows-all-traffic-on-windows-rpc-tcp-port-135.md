# Azure Network Security Group allows all traffic on Windows RPC (TCP Port 135)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-windows-rpc-tcp-port-135
Severity: Medium
Type: Detection
MITRE: T1686.001 (T1686.001) (T1686.001)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Unrestricted inbound access on TCP port 135 (Windows RPC) within Azure Network Security Groups poses a significant security risk. This allows attackers to potentially exploit vulnerabilities in RPC services, leading to unauthorized access and control of affected Virtual Machines. Azure Network Security Groups (NSGs) control network traffic to and from Azure resources. Improperly configured NSGs, specifically those permitting unrestricted inbound traffic on port 135, bypass essential security controls. Attackers can leverage this misconfiguration to initiate various attacks, including remote code execution, data exfiltration, and lateral movement within the cloud environment. The impact of this misconfiguration could range from unauthorized access to sensitive data and resources to complete compromise of Virtual Machines. Restricting access to known trusted IP addresses significantly reduces the attack surface, improving the overall security posture. This is crucial for protecting against both automated scans and targeted attacks exploiting known RPC vulnerabilities. Implement least privilege access by configuring NSGs to allow inbound traffic on port 135 only from explicitly trusted IP addresses or specific Virtual Machines. Regularly review and update the NSG rules, ensuring only necessary traffic is permitted. Utilize network segmentation to further isolate Virtual Machines and limit the impact of potential breaches.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
