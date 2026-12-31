# Azure Network Security Group having Inbound rule overly permissive to all traffic on any protocol
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000137
FType: Azure Network Security Group having Inbound rule overly permissive to all traffic on any protocol
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-having-inbound-rule-overly-permissive-to-all-traffic-on-any-protocol

## Description

Overly permissive inbound rules in Azure Network Security Groups (NSGs) allow unauthorized network traffic, potentially leading to significant security breaches. NSGs control inbound and outbound network traffic to Azure Virtual Machines based on rules specifying source/destination IP addresses, ports, and protocols. Failing to restrict traffic appropriately exposes Virtual Machines to attacks from untrusted IP addresses using any protocol and port. Network Security Groups with overly permissive inbound rules lack essential network segmentation. This misconfiguration exposes Virtual Machines to various attacks, including port scanning, unauthorized access, and data breaches. Attackers can exploit this to gain unauthorized access, potentially leading to data exfiltration, malware infections, or complete system compromise. The impact of this misconfiguration is severe, ranging from data breaches and service disruptions to complete system compromise. Restricting inbound traffic to only authorized sources, protocols, and ports minimizes the attack surface and significantly improves security posture. This best practice ensures that only legitimate network traffic reaches Virtual Machines, preventing unauthorized access and protecting sensitive data. To mitigate this, implement the principle of least privilege. Configure NSGs with highly restrictive rules, only allowing necessary inbound traffic from trusted IP addresses and specifying the exact protocols and ports. Regularly review and update NSG rules to adapt to evolving security needs and remove any obsolete or overly permissive rules. Monitor network traffic for suspicious activity.

## Remediation

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses and Port ranges OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
