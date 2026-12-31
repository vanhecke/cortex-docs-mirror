# Azure Network Security Group allows all traffic on Telnet (TCP Port 23)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000187
FType: Azure Network Security Group allows all traffic on Telnet (TCP Port 23)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-telnet-tcp-port-23

## Description

Azure Network Security Groups (NSGs) permitting inbound Telnet traffic (TCP port 23) pose a significant security risk. Telnet transmits data in plain text, making it highly vulnerable to eavesdropping and man-in-the-middle attacks. The NSG's rule allowing all traffic on TCP port 23 exposes connected Virtual Machines to unauthorized access. Attackers could exploit this misconfiguration to gain control of these Virtual Machines, potentially leading to data breaches, lateral movement within the network, and service disruptions. This lack of restriction significantly increases the attack surface. The impact of this misconfiguration could be severe, resulting in data exfiltration, system compromise, and reputational damage. Restricting access to only trusted sources is crucial for minimizing the risk of unauthorized access and maintaining data integrity. Proactive security measures are essential to prevent potential attacks. To mitigate this risk, immediately disable or remove the NSG rule allowing all traffic on TCP port 23. Implement a least-privilege access model, only allowing Telnet access from explicitly defined, trusted IP addresses. Regularly review and update the NSG rules to ensure they reflect current security requirements.

## Remediation

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal Select 'All services' Select 'Network security groups', under Networking Select the Network security group you need to modify Select 'Inbound security rules' under Settings Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes
