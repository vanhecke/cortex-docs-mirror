# Azure Network Security Group allows all traffic on FTP-Data (TCP Port 20)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-ftp-data-tcp-port-20
Severity: Medium
Type: Detection
MITRE: T1133 (T1133) (T1133)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting all inbound traffic on FTP-Data port 20 represent a significant security misconfiguration. This exposes Virtual Machines to unauthorized access and potential data breaches. The FTP-Data port (TCP 20) is used for transferring files. An NSG rule allowing unrestricted inbound traffic on this port bypasses fundamental security controls. Attackers could exploit this misconfiguration to anonymously access and potentially exfiltrate sensitive data from the affected Virtual Machines. Lack of proper access control increases the risk of data breaches and compromises. The impact of this misconfiguration includes unauthorized file access, data exfiltration, and potential malware infections. Restricting access to known IP addresses minimizes the attack surface and ensures only authorized entities can connect. This best practice limits the potential damage from a compromised account or system. To mitigate this risk, implement NSG rules that only allow FTP-Data traffic from explicitly trusted IP addresses. Regularly review and update these rules, removing any unnecessary or outdated entries. Consider using more secure protocols like SFTP or FTPS instead of FTP, which lack built-in security features.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
