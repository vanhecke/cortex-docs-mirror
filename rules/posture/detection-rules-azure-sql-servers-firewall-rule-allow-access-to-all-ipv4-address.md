# Azure SQL Servers Firewall rule allow access to all IPV4 address
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SQL_SERVER
Clouds: AZURE
FID: 60000504
FType: Azure SQL Servers Firewall rule allow access to all IPV4 address
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-sql-servers-firewall-rule-allow-access-to-all-ipv4-address

## Description

Azure SQL Servers with firewall rules permitting access from all IPv4 addresses present a significant security risk. This misconfiguration exposes the SQL Server to unauthorized access and potential data breaches from any internet-connected device. Azure SQL Server firewall rules control network access to the database. A rule allowing access from '0.0.0.0' to '255.255.255.255' effectively disables the firewall, bypassing all security controls. Attackers could exploit this to gain unauthorized access, leading to data exfiltration, modification, or deletion. Compromise of the SQL Server could also facilitate further attacks on the organization's infrastructure. The impact of this misconfiguration could be severe, ranging from data breaches and financial losses to reputational damage and regulatory penalties. Restricting access to only trusted IP addresses is crucial for maintaining data security and preventing unauthorized access. This best practice minimizes the attack surface, reducing the risk of exploitation. Implement a least privilege access model. Configure firewall rules to allow access only from explicitly trusted IP addresses or subnets. Regularly review and update these rules, removing any outdated or unnecessary entries. Consider using Azure Active Directory (Azure AD) authentication for enhanced security.

## Remediation

Log in to Azure Portal Navigate to the 'SQL servers' dashboard Click on the reported SQL server Click on 'Networking' under Security In 'Public access' tab, Under Firewall rules, Delete the rule which has 'Start IP' as 0.0.0.0 and 'End IP' as 255.255.255.255 Click on 'Save'
