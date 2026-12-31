# Azure Network Security Group having Inbound rule overly permissive to all traffic on UDP protocol
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000139
FType: Azure Network Security Group having Inbound rule overly permissive to all traffic on UDP protocol
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-having-inbound-rule-overly-permissive-to-all-traffic-on-udp-protocol

## Description

Overly permissive inbound UDP rules on Azure Network Security Groups (NSGs) allow unauthorized network access, potentially leading to data breaches and service disruptions. Azure NSGs control network traffic to Virtual Machines by defining inbound and outbound rules. A rule allowing all UDP traffic exposes the Virtual Machine to various attacks, including UDP floods, port scans, and exploitation of UDP-based services. Untrusted IPs can easily initiate malicious activities. Failure to restrict UDP access creates a significant security risk. The impact of this misconfiguration could be substantial, ranging from denial-of-service attacks to complete compromise of the Virtual Machine and its associated data. Restricting inbound UDP traffic to only necessary sources and ports significantly reduces the attack surface, enhancing the security posture. Implement least privilege by creating NSG rules that only allow specific UDP traffic from trusted IP addresses and ports. Regularly review and update NSG rules to reflect changes in application requirements and security posture.

## Remediation

Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses and Port ranges OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
