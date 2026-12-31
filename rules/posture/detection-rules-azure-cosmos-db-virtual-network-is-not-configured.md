# Azure Cosmos DB Virtual network is not configured
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_COSMOS_DB
Clouds: AZURE
FID: 60000595
FType: Azure Cosmos DB Virtual network is not configured
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-cosmos-db-virtual-network-is-not-configured

## Description

Azure Cosmos DB instances lacking Virtual Network configuration are exposed to unauthorized access. This misconfiguration allows any entity with valid authorization tokens to access the database, regardless of origin. Azure Cosmos DB's default accessibility allows connections from any network. Without Virtual Network restrictions, attackers could potentially leverage compromised credentials or stolen tokens to access sensitive data. This bypasses network-based security controls and increases the risk of data breaches. The impact of this misconfiguration includes unauthorized data access, modification, or exfiltration. Restricting access via Virtual Network enforces the principle of least privilege, limiting potential attack surface and improving overall database security posture. This protects sensitive data by controlling access based on network location. To mitigate this, configure a Virtual Network for each Azure Cosmos DB instance. Restrict access to only necessary subnets within your virtual network. Regularly review and update allowed subnet configurations to maintain a strong security posture and minimize the blast radius of a potential compromise.

## Remediation

Manual steps: Azure Cosmos DB - Manual remediation steps: Refer to the following URL to configure Virtual networks on your Cosmos DB: https://docs.microsoft.com/en-us/azure/cosmos-db/how-to-configure-vnet-service-endpoint
