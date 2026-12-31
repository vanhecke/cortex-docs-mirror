# Azure Cosmos DB IP range filter not configured
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_COSMOS_DB
Clouds: AZURE
FID: 60000448
FType: Azure Cosmos DB IP range filter not configured
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-cosmos-db-ip-range-filter-not-configured

## Description

Azure Cosmos DB instances lacking IP range filtering are exposed to unauthorized access from the internet. This misconfiguration allows any IP address to connect to the database, bypassing intended security controls. Azure Cosmos DB offers IP filtering as a security setting to restrict access to specific IP addresses or ranges. Without this enabled, the database is publicly accessible, increasing the risk of data breaches, unauthorized data modification, and denial-of-service attacks. Attackers can exploit this to gain sensitive data or disrupt operations. The impact of this misconfiguration could be severe, ranging from data exfiltration and unauthorized modifications to complete database compromise and service disruption. Enforcing IP restrictions is crucial for limiting the attack surface and protecting sensitive data. Only authorized IP addresses should be permitted access. To mitigate this, configure IP range filtering on all Azure Cosmos DB instances. Define a specific set of allowed IP addresses or ranges that represent trusted sources. Regularly review and update these allowed IPs to reflect changes in network infrastructure and security policies. Consider using private endpoints for enhanced security.

## Remediation

Log in to the Azure Portal Go to Azure Cosmos DB Select the reported Cosmos DB resource Click on 'Networking' under 'Settings' Go to the 'Public access' tab Click on 'Selected networks' radio button Under 'Firewall', add allowed IP ranges Click on 'Save'
