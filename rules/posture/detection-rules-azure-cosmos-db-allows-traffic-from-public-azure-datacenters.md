# Azure Cosmos DB allows traffic from public Azure datacenters

ID: posture/detection-rules-azure-cosmos-db-allows-traffic-from-public-azure-datacenters
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Cosmos DB instances permitting traffic from public Azure datacenters present a significant security risk. This misconfiguration allows connections from a broad range of IP addresses, effectively bypassing intended firewall restrictions. Azure Cosmos DB's 'Accept connections from within public Azure datacenters' setting allows connections from any IP address within Azure's public infrastructure. Bypassing granular IP address control increases the attack surface, making the database susceptible to unauthorized access from malicious actors within the Azure cloud. Untrusted IPs can easily exploit this broad access. The impact of this misconfiguration is extensive, potentially leading to data breaches, unauthorized data modification, and service disruption. Restricting access to authorized IP addresses ensures that only trusted clients can interact with the database, significantly reducing the risk of compromise. This best practice enhances the security posture by minimizing the attack surface. To mitigate this risk, disable the 'Accept connections from within public Azure datacenters' setting for all Azure Cosmos DB instances. Instead, explicitly define allowed IP addresses using the firewall settings, limiting access to only trusted sources. Regularly review and update the allowed IP list to maintain a strong security posture.

## Response

Manual steps: Azure Cosmos DB - Manual remediation steps: Log in to the Azure Portal Go to Azure Cosmos DB service Select the reported Azure Cosmos DB account Click on 'Firewall and virtual networks' under 'Settings' Unselect 'Accept connections from within public Azure datacenters' option under 'Exceptions' Click on 'Save'
