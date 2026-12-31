# Azure MySQL database flexible server using insecure TLS version
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_MY_SQL_FLEXIBLE_SERVER
Clouds: AZURE
FID: 60000681
FType: Azure MySQL database flexible server using insecure TLS version
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-mysql-database-flexible-server-using-insecure-tls-version

## Description

Azure MySQL database flexible servers configured with insecure TLS versions present a significant security risk. Using outdated TLS protocols exposes the database to potential "man-in-the-middle" attacks and data breaches, compromising sensitive information. Azure MySQL flexible servers offer TLS configuration settings to control the accepted TLS versions. Failing to enforce strong TLS versions allows attackers to intercept and decrypt communications between applications and the database. This lack of encryption creates a vulnerability to eavesdropping and data manipulation. A misconfiguration enabling insecure TLS versions can lead to unauthorized data access, modification, or exfiltration. Maintaining strong encryption is crucial for data confidentiality and integrity. Using the latest TLS version protects against known vulnerabilities in older protocols. To mitigate this risk, enforce the use of the latest TLS version supported by your Azure MySQL flexible servers. Regularly review and update your TLS settings, ensuring they align with security best practices and industry standards. Restrict access to the database server through network security groups and only allow trusted IP addresses.

## Remediation

Manual steps: Azure MySQL Flexible Server - Manual remediation steps: Log in to the Azure portal Go to Azure Database for MySQL flexible servers dashboard Click on the reported MySQL flexible server Click on 'Server parameters' under 'Settings' In the search box, type in 'require_secure_transport' and make sure VALUE is set to 'ON' if it is not already set. In the search box, type in 'tls_version' and Set VALUE to TLSV1.2 or above for tls_version.
