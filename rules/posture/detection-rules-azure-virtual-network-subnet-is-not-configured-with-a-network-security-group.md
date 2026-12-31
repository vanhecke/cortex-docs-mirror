# Azure Virtual Network subnet is not configured with a Network Security Group
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBNET
Clouds: AZURE
FID: 60000239
FType: Azure Virtual Network subnet is not configured with a Network Security Group
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-network-subnet-is-not-configured-with-a-network-security-group

## Description

Azure Virtual Network subnets lacking associated Network Security Groups (NSGs) present a significant security misconfiguration. Azure Virtual Networks utilize subnets to organize virtual machines and other resources. NSGs filter network traffic based on pre-defined rules, enhancing security by controlling inbound and outbound connections. Omitting an NSG from a subnet leaves all resources within that subnet vulnerable to unauthorized access and attacks, potentially leading to data breaches or service disruptions. Untrusted IPs can freely access resources within the unprotected subnet. The impact of this misconfiguration is substantial, exposing all VMs and resources in the affected subnet to various threats. Implementing NSGs at the subnet level provides a crucial layer of defense, enforcing consistent security policies across all resources within a subnet. This greatly reduces the attack surface and limits the potential damage from successful exploits. To mitigate this risk, associate an NSG with each subnet. Configure appropriate inbound and outbound rules within the NSG to allow only necessary network traffic. Regularly review and update NSG rules to adapt to changing security needs. Prioritize least privilege access principles when defining rules. For more information, https://learn.microsoft.com/en-gb/archive/blogs/igorpag/azure-network-security-groups-nsg-best-practices-and-lessons-learned https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview#limitations Note: This policy will not report for subnets used by Azure Firewall Subnet, Azure Firewall Management Subnet, Gateway Subnet, NetApp File Share, Route Server Subnet, Private endpoints and Private links as Azure recommends not to configure Network Security Group (NSG) for these services.

## Remediation

Log in to the Azure Portal. Select 'Virtual Networks', and select the virtual network you need to modify. Select 'Subnets', and select the subnet you need to modify. Select the Network security group (NSG) you want to associate with the subnet. 'Save' your changes.
