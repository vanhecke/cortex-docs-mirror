# Azure Network Security Group allows all traffic on MSQL (TCP Port 4333)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-msql-tcp-port-4333
Severity: Medium
Type: Detection
MITRE: T1686.001 (T1686.001) (T1686.001)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on TCP port 4333, used by MSQL, pose a significant security risk. The NSG's rule allowing all traffic on port 4333 exposes MSQL instances to unauthorized access from any IP address. Untrusted IPs can connect to the database, leading to data breaches, unauthorized data modification, or even complete server compromise. Attackers could exploit this misconfiguration to gain unauthorized access and execute malicious activities. The impact of this misconfiguration includes data loss, regulatory fines for non-compliance, reputational damage, and potential financial losses. Restricting access to known IP addresses, and only allowing necessary traffic, significantly reduces the attack surface and enhances the security posture. To mitigate this, configure NSGs to only allow inbound traffic on port 4333 from explicitly trusted IP addresses. Implement least privilege access control, limiting access only to authorized users and applications. Regularly review and update the allowed IP address list to reflect current requirements.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
