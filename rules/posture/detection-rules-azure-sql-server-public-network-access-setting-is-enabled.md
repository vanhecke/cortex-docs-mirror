# Azure SQL server public network access setting is enabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SQL_SERVER
Clouds: AZURE
FID: 60000975
FType: Azure SQL server public network access setting is enabled
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-sql-server-public-network-access-setting-is-enabled

## Description

Azure SQL servers with public network access enabled are susceptible to unauthorized access and exploitation. Enabling public network access exposes the database server to the internet, increasing the attack surface. The Azure SQL server's public network access setting controls whether the server is accessible from the public internet. Disabling this setting restricts access, mitigating the risk of unauthorized connections and data breaches. Untrusted IPs can easily connect, potentially leading to data exfiltration, ransomware attacks, or server compromise. A misconfiguration in this setting allows attackers to bypass security measures and directly access the database. This exposes sensitive data to unauthorized access, resulting in data breaches, regulatory fines, and reputational damage. Restricting access only to trusted sources ensures data confidentiality and integrity. Implement IP-based firewall rules at the server level to only allow connections from specific trusted IP addresses or virtual networks. Alternatively, utilize private endpoints to isolate the SQL server within a virtual network, preventing direct internet access. Regularly review and update these rules to maintain optimal security.

## Remediation

Manual steps: Azure SQL Server - Manual remediation steps: Navigate to reported SQL Server in the Azure portal. Under Security, select Networking. Under Public network access, select Disable. Click Save. NOTE: This setting takes effect immediately upon application. Disabling public access without first configuring private endpoints or virtual network service endpoints will result in immediate connection loss.
