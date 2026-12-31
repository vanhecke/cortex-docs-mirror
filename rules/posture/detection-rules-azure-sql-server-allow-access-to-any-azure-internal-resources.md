# Azure SQL Server allow access to any Azure internal resources
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SQL_SERVER
Clouds: AZURE
FID: 60000084
FType: Azure SQL Server allow access to any Azure internal resources
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-sql-server-allow-access-to-any-azure-internal-resources

## Description

Azure SQL Servers allowing access from any Azure internal resource presents a significant security risk. This misconfiguration exposes the database to unauthorized access from any Azure resource, regardless of its origin or purpose. Azure SQL Server's firewall settings control network access. A configuration with both start and end IP addresses set to '0.0.0.0' effectively disables the firewall, granting access from all Azure internal networks. This opens the database to potential attacks from compromised or malicious resources within the Azure environment, leading to data breaches or unauthorized modifications. The impact of this misconfiguration is severe, potentially exposing sensitive data to unauthorized access and modification. Restricting access to only trusted IP addresses or Virtual Networks is crucial to maintaining data integrity and confidentiality. It significantly reduces the attack surface and minimizes the risk of data breaches. Mitigation involves configuring Azure SQL Server firewall rules to allow access only from specific IP addresses or Virtual Networks. Implement Virtual Network rules to further restrict access to authorized resources only. Regularly review and update these rules to ensure they align with security best practices and reflect current needs.

## Remediation

Manual steps: Azure SQL Server - Manual remediation steps: Log in to Azure Portal Navigate to the 'SQL servers' dashboard Click on the reported SQL server Click on 'Networking' under Security Unselect 'Allow Azure services and resources to access this server' under Exceptions if selected. Remove any firewall rule which allows access to 0.0.0.0 in startIpAddress and endIpAddress if any. Click on 'Save'
