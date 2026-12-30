# Azure Network Security Group allows all traffic on ports which are not commonly used

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-ports-which-are-not-commonly-used
Severity: Medium
Type: Detection
MITRE: T1686.001 (T1686.001) (T1686.001)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting inbound traffic on uncommon ports pose a significant security risk. Ports excluded from this rule are 20, 21, 22, 23, 25, 53, 80, 135, 137, 138, 443, 445, 1433, 1434, 3306, 3389, 4333, 5432, 5500 and 5900. These open ports create attack surfaces for malicious actors. NSGs control network traffic to and from Azure resources like Virtual Machines. A misconfiguration allowing all traffic on non-standard ports exposes the Virtual Machine to various attacks, including unauthorized access, data breaches, and malware infections. Restricting access to only necessary ports and IP addresses minimizes this risk. The impact of this misconfiguration is potentially severe, ranging from unauthorized access to complete system compromise. A well-defined and restrictive NSG rule set ensures that only legitimate traffic reaches the Virtual Machine. This reduces the attack surface and strengthens the overall security posture. Implement a least-privilege approach to NSG rules. Explicitly define allowed ports and IP addresses, limiting access to only trusted sources. Regularly review and update NSG rules to reflect changes in application requirements and security best practices. Prioritize using trusted IP addresses within the NSG rules.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
