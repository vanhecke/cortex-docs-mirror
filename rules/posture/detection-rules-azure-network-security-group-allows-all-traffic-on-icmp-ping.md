# Azure Network Security Group allows all traffic on ICMP (Ping)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000196
FType: Azure Network Security Group allows all traffic on ICMP (Ping)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-icmp-ping

## Description

Azure Network Security Groups (NSGs) permitting unrestricted ICMP (Ping) traffic pose a significant security risk. Unrestricted ICMP allows attackers to easily scan for active systems, identify potential targets, and perform reconnaissance for further attacks. The ICMP protocol, while useful for diagnostics, presents a substantial attack vector if left unconstrained. An NSG allowing all ICMP traffic exposes all associated virtual machines to ping sweeps and other reconnaissance techniques, increasing the likelihood of successful exploitation. Attackers can leverage this information to identify vulnerable systems and launch targeted attacks. The impact of this misconfiguration includes increased exposure to network scanning and reconnaissance, facilitating subsequent attacks and potentially leading to data breaches or system compromise. Restricting ICMP access improves network security by limiting the surface area available for attackers to probe and exploit. To mitigate this, implement NSG rules that explicitly deny all ICMP traffic by default. Then, create specific, limited allow rules for ICMP only to trusted static IP addresses. Regularly review and update these rules, removing any outdated or unnecessary entries to maintain a strong security posture.

## Remediation

Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
