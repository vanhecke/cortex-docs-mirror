# Azure Cosmos DB Private Endpoint Connection is not configured
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_COSMOS_DB
Clouds: AZURE
FID: 60000596
FType: Azure Cosmos DB Private Endpoint Connection is not configured
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-cosmos-db-private-endpoint-connection-is-not-configured

## Description

Azure Cosmos DB instances lacking private endpoint connections expose sensitive data to unauthorized access via public networks. This misconfiguration increases the risk of data breaches and compromises. Azure Cosmos DB allows connections via public endpoints by default. Without a private endpoint and restrictive network security group (NSG) rules, untrusted IPs can access the database, potentially leading to data exfiltration, unauthorized modification, or complete database compromise. This bypasses the security provided by virtual networks and their associated controls. The impact of this misconfiguration includes data loss, regulatory non-compliance, and reputational damage. Enforcing private endpoint connections ensures that only authorized virtual networks can access the Cosmos DB instance, significantly reducing the attack surface and enhancing data security. This best practice aligns with the principle of least privilege. To mitigate this risk, configure a private endpoint for each Azure Cosmos DB instance. Restrict network access using NSGs, allowing only trusted IP addresses or virtual networks to connect. Regularly review and update these rules to maintain strong security posture. Ensure all connections leverage the private endpoint for secure access.

## Remediation

Refer to the following URL to configure Private endpoints on your Cosmos DB: https://docs.microsoft.com/en-us/azure/cosmos-db/how-to-configure-private-endpoints
