# Azure PostgreSQL database flexible server configured with overly permissive network access

ID: posture/detection-rules-azure-postgresql-database-flexible-server-configured-with-overly-permissive-network-access
Severity: High
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure PostgreSQL flexible servers with public network access are susceptible to unauthorized connections. Publicly accessible servers increase the attack surface, exposing them to malicious actors who can exploit misconfigurations and gain unauthorized access to sensitive data. Azure PostgreSQL flexible servers should ideally be configured with private access using VNet integration or a firewall. Without these restrictions, any IP address can connect to the database server. This misconfiguration could allow attackers to perform reconnaissance, data breaches, or even take complete control of the server, leading to significant data loss and service disruption. The impact of this misconfiguration is extensive, ranging from unauthorized data access and modification to complete server compromise. Restricting network access to only trusted IPs or VNets is crucial for mitigating risks and ensuring data security. A well-defined perimeter significantly reduces the likelihood of successful attacks. To remediate this, configure your Azure PostgreSQL flexible server with private endpoint connectivity via VNet integration. Alternatively, use firewall rules to limit access to specific IP addresses or address ranges that are explicitly trusted. Regularly review and update these rules to reflect changes in your network infrastructure and security policies.

## Response

Manual steps: Azure PostgreSQL Flexible Server - Manual remediation steps: If the PostgreSQL flexible server is intended to be accessed by authorized public IPs, restrict IP addresses to a known list and make sure the IP range 0.0.0.0 - 255.255.255.255 is not in the firewall rules. To add or to remove IPs refer below URL: https://docs.microsoft.com/en-gb/azure/postgresql/flexible-server/how-to-manage-firewall-portal#manage-existing-firewall-rules-through-the-azure-portal To create new PostgreSQL database flexible server with Private access (VNet Integration), refer below URL: https://docs.microsoft.com/en-gb/azure/postgresql/flexible-server/quickstart-create-server-portal Note: Once PostgreSQL database flexible server is created; You can't change the connectivity method after. For example, if you select Public access (allowed IP addresses) when you create the server, you can't change to Private access (VNet Integration) after the server is created.
