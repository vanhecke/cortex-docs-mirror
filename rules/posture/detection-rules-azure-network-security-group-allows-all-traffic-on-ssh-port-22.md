# Azure Network Security Group allows all traffic on SSH port 22

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-ssh-port-22
Severity: Medium
Type: Detection
MITRE: T1133 (T1133) (T1133)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on SSH port 22 pose a significant security risk. Open SSH access without proper restrictions exposes resources to unauthorized connections and potential compromise. The NSG's rule allowing all inbound traffic on port 22 bypasses fundamental security best practices. This misconfiguration allows any IP address to connect to the resources via SSH, increasing the risk of brute-force attacks, unauthorized access, and data breaches. Attackers could exploit this to gain initial access and escalate privileges within the resources. The impact of this misconfiguration is the potential for complete system compromise, data exfiltration, and lateral movement within the organization's network. Restricting SSH access to only trusted IP addresses minimizes the attack surface and reduces the likelihood of successful attacks. Implementing strong access controls prevents unauthorized access and protects sensitive data. To remediate this, configure the NSG to only allow SSH connections from explicitly defined trusted IP addresses. Regularly review and update the allowed IP list, and consider using multi-factor authentication for SSH access for enhanced security. Restricting access to only necessary users and implementing strong passwords further enhances security.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
