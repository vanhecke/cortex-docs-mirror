# Azure SQL server using insecure TLS version
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SQL_SERVER
Clouds: AZURE
FID: 60000617
FType: Azure SQL server using insecure TLS version
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-sql-server-using-insecure-tls-version

## Description

Azure SQL servers employing insecure TLS versions are susceptible to eavesdropping and data breaches. Using outdated TLS protocols leaves the connection vulnerable to man-in-the-middle attacks, allowing attackers to intercept sensitive data transmitted between the database server and client applications. Azure SQL Server's TLS settings control the encryption level of connections. A misconfiguration involving insecure TLS versions exposes the database to various attacks. Attackers can decrypt data in transit, leading to data exfiltration, unauthorized access, and potential compliance violations. The impact of this misconfiguration includes data breaches, loss of sensitive information, and reputational damage. Implementing strong encryption through modern TLS versions ensures data confidentiality and integrity. It protects against unauthorized access and strengthens the overall security posture. To mitigate this risk, enforce the use of TLS 1.2 or higher for all Azure SQL servers. Regularly update and monitor the TLS settings.

## Remediation

Manual steps: Azure SQL Server - Manual remediation steps: Log in to the Azure Portal Select 'SQL servers' Click on the reported SQL server instance you wanted to modify Navigate to Security -> Networking -> Connectivity Under 'Encryption in transit' section, Set 'Minimum TLS Version' to 'TLS 1.2' or higher. Click on 'Save'
