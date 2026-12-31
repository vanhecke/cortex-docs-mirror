# Azure Database for MySQL flexible server public network access setting is enabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_MY_SQL_FLEXIBLE_SERVER
Clouds: AZURE
FID: 60000990
FType: Azure Database for MySQL flexible server public network access setting is enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-database-for-mysql-flexible-server-public-network-access-setting-is-enabled

## Description

Azure Database for MySQL flexible servers with public network access enabled pose a significant security risk. Publicly accessible servers are vulnerable to unauthorized access and exploitation. Azure Database for MySQL flexible servers, by default, can be configured to allow public network access. Disabling this setting restricts access to only trusted networks, significantly reducing the attack surface. Failure to implement this best practice exposes the database to untrusted IPs, potentially leading to data breaches, unauthorized modifications, and service disruptions. The impact of this misconfiguration could be severe, ranging from data exfiltration to complete system compromise. Restricting network access to trusted entities mitigates these risks by limiting potential entry points for malicious actors. Implementing strong access controls is crucial for maintaining data integrity and confidentiality. To remediate, disable public network access for all Azure Database for MySQL flexible servers. Instead, leverage virtual network rules, private endpoints, or IP-based firewall rules to allow access only from trusted IP addresses or virtual networks. Regularly review and update these access control lists to maintain a strong security posture.

## Remediation

To configure IP-based strict server-level firewall rules on your MySQL server, follow below URL: https://learn.microsoft.com/en-gb/azure/mysql/flexible-server/how-to-manage-firewall-portal To configure virtual-network rules on your MySQL server, follow below URL: https://learn.microsoft.com/en-gb/azure/mysql/flexible-server/how-to-manage-virtual-network-portal To configure private endpoints on your MySQL server, follow below URL: https://learn.microsoft.com/en-gb/azure/mysql/flexible-server/how-to-networking-private-link-portal NOTE: These settings take effect immediately after they're applied. You might experience connection loss if you don't meet the requirements for each setting.
