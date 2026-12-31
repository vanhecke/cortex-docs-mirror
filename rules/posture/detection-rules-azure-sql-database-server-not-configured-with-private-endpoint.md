# Azure SQL Database server not configured with private endpoint
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SQL_SERVER
Clouds: AZURE
FID: 60000827
FType: Azure SQL Database server not configured with private endpoint
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-sql-database-server-not-configured-with-private-endpoint

## Description

Azure SQL Database servers lacking private endpoints expose them to unauthorized access from untrusted IPs, potentially leading to data breaches or service disruptions. This misconfiguration allows connections from any network, bypassing network security controls. Azure SQL Database servers communicate over the public internet if a private endpoint isn't configured. This exposes them to attacks originating from untrusted IP addresses, including malicious actors scanning for vulnerable databases. Bypassing private endpoint setup undermines the security afforded by virtual networks and network segmentation. The impact of this misconfiguration is the potential for unauthorized access to sensitive data stored in the database, leading to data exfiltration, modification, or deletion. Employing private endpoints ensures that only authorized virtual networks can access the database, significantly reducing the attack surface and improving security posture. To mitigate this, enforce the use of private endpoints for all Azure SQL Database servers. Restrict network access to only trusted IP addresses or virtual networks via Network Security Groups or Azure Firewall. Regularly review and update network security rules to maintain a secure configuration.

## Remediation

Login to Azure Portal Navigate to 'SQL Servers' and select the reported server In the left menu under 'Security', select 'Networking'. Select the 'Private access' tab and click '+ Create a private endpoint'. On the 'Basics' tab, fill in the Subscription, Resource group, a Name for the endpoint, and the Region, then click Next. On the 'Resource' tab, confirm the Target sub-resource is sqlServer and click Next. On the 'Virtual Network' tab, select your target 'Virtual network' and 'Subnet', then click Next. On the 'DNS' tab, ensure 'Integrate with private DNS zone' is set to 'Yes' and click Next. Click 'Create'. Refer to below link for step by step process: https://learn.microsoft.com/en-us/azure/private-link/tutorial-private-endpoint-sql-portal
