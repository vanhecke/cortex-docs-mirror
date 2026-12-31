# Azure Network Security Group having Inbound rule overly permissive to all traffic on TCP protocol
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000138
FType: Azure Network Security Group having Inbound rule overly permissive to all traffic on TCP protocol
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-having-inbound-rule-overly-permissive-to-all-traffic-on-tcp-protocol

## Description

Overly permissive inbound TCP rules on Azure Network Security Groups (NSGs) allow unauthorized network access to virtual machines, increasing the risk of compromise. Azure NSGs control inbound and outbound network traffic to virtual machines based on rules specifying source/destination IP addresses, ports, and protocols. An NSG with an overly permissive rule allowing all TCP traffic exposes the virtual machine to attacks from untrusted IPs. Attackers can exploit this misconfiguration to gain unauthorized access and potentially deploy malware or exfiltrate data. The impact of this misconfiguration could range from unauthorized access and data breaches to complete system compromise. Restricting network access to only authorized sources and ports mitigates the risk of successful attacks, improving overall security posture. This best practice minimizes the attack surface and improves the ability to detect and respond to malicious activity. Implement least privilege principle by explicitly defining allowed source IP addresses, ports, and protocols for each NSG rule. Regularly review and update NSG rules, revoking unnecessary permissions. Monitor network traffic for suspicious activity and proactively identify and remediate overly permissive rules.

## Remediation

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses and Port ranges OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
