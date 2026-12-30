# Azure Network Security Group allows all traffic on Windows SMB (TCP Port 445)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-windows-smb-tcp-port-445
Severity: Medium
Type: Detection
MITRE: T1686.001 (T1686.001) (T1686.001)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on TCP port 445, used by the Windows Server Message Block (SMB) protocol, pose a significant security risk. This misconfiguration exposes systems to unauthorized access and potential attacks. The SMB protocol facilitates file and printer sharing, and allowing unrestricted access on port 445 enables attackers to easily access shared resources. Untrusted IPs can exploit this misconfiguration to gain unauthorized access to sensitive data or execute malicious code, leading to data breaches or system compromises. Restricting access only to trusted sources mitigates this risk. The impact of this misconfiguration could range from data exfiltration and ransomware attacks to complete system compromise. Implementing least privilege access by limiting access to specific IPs, or using trusted services, reduces the attack surface and minimizes the potential damage. Restricting SMB access to authorized entities ensures that only legitimate users can access shared resources. To remediate this issue, review and modify the NSG rules. Restrict inbound traffic on TCP port 445 to only trusted IP addresses or virtual networks. Consider implementing application gateways or web application firewalls for additional security layers. Regularly review and update NSG rules to reflect changes in network infrastructure and security requirements.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
