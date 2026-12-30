# Azure Network Security Group allows all traffic on NetBIOS DNS (TCP Port 53)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-netbios-dns-tcp-port-53
Severity: Medium
Type: Detection
MITRE: T1190 (T1190) (T1190)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on DNS TCP port 53 represent a significant security risk. This misconfiguration exposes Virtual Machines to potential attacks and data breaches. The NSG's role is to control network traffic to and from Azure resources. Allowing all inbound traffic on port 53 bypasses this crucial security layer. Attackers could leverage this to perform DNS amplification attacks, exfiltration of sensitive data through DNS tunneling, or compromise Virtual Machines through malicious DNS responses. Untrusted IPs could easily gain unauthorized access. The impact of this misconfiguration could include DNS spoofing, denial-of-service attacks, and data breaches. Restricting access to known, trusted IP addresses for DNS minimizes the attack surface and enhances security posture. This principle of least privilege is essential for mitigating risks. Implement a principle of least privilege by configuring NSGs to allow DNS traffic only from explicitly defined, trusted IP addresses. Regularly review and update the allowed IP addresses. Employ network segmentation to further isolate resources and minimize the impact of a potential breach.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
