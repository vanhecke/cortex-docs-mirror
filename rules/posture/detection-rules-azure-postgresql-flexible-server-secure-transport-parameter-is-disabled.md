# Azure PostgreSQL flexible server secure transport parameter is disabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_POSTGRE_SQL_FLEXIBLE_SERVER
Clouds: AZURE
FID: 60000976
FType: Azure PostgreSQL flexible server secure transport parameter is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-postgresql-flexible-server-secure-transport-parameter-is-disabled

## Description

Azure PostgreSQL flexible servers with disabled secure transport (SSL) are vulnerable to man-in-the-middle attacks. Disabling SSL allows unencrypted communication between the server and client applications, exposing sensitive data during transit. Azure PostgreSQL flexible servers utilize the secure transport setting to enable SSL encryption for all client connections. A misconfiguration where this setting is disabled exposes the database to eavesdropping and data breaches. Attackers can intercept unencrypted traffic, potentially leading to data exfiltration, unauthorized access, and disruption of services. The impact of this misconfiguration is significant, potentially resulting in data breaches, regulatory non-compliance, and reputational damage. Enabling secure transport encrypts all communication, protecting sensitive data and ensuring the confidentiality and integrity of database interactions. It's a critical security control to prevent unauthorized access and data theft. To mitigate this risk, ensure the secure transport parameter is enabled for all Azure PostgreSQL flexible servers. Regularly audit the configuration of these servers to verify that SSL is enforced.

## Remediation

Log in to the Azure Portal Navigate to 'Azure Database for PostgreSQL flexible server' Click on the reported PostgreSQL flexible server Navigate to Settings -> Server parameters Search for parameter 'require_secure_transport' and set VALUE to 'ON' and You can also set min TLS version by setting 'ssl_min_protocol_version' server parameter as per your business requirement. Click on 'Save'
