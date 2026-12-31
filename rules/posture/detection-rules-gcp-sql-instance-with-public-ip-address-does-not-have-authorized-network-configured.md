# GCP SQL Instance with public IP address does not have authorized network configured
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000858
FType: GCP SQL Instance with public IP address does not have authorized network configured
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-sql-instance-with-public-ip-address-does-not-have-authorized-network-configured

## Description

Publicly accessible Google Cloud SQL instances lacking authorized networks pose a significant security risk. Unauthorized connections can compromise sensitive data stored within the database. Cloud SQL instances with public IP addresses should always have authorized networks configured. Without this, any entity can connect to the database, bypassing security controls and potentially leading to data breaches, unauthorized modifications, or denial-of-service attacks. This misconfiguration exposes the database to untrusted IPs. The impact of this misconfiguration includes data exfiltration, database manipulation, and service disruption. Restricting access to authorized networks only minimizes the attack surface and ensures only trusted clients can connect to the database. To mitigate this risk, configure authorized networks for all Cloud SQL instances with public IP addresses. Alternatively, use the Cloud SQL Proxy for secure connections, eliminating the need for public IP access altogether. Regularly review and update authorized networks to reflect current security needs.

## Remediation

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: If public IP is not needed for the SQL instance, it is recommeded to remove the Public IP from the instance. Any changes to the public IP should be made according to the organization needs and policies. To remove the public IP for from a SQL instance, please refer to the URLs given below: For MySQL: https://cloud.google.com/sql/docs/mysql/configure-ip#disable-public For PostgreSQL: https://cloud.google.com/sql/docs/postgres/configure-ip#disable-public For SQL Server: https://cloud.google.com/sql/docs/sqlserver/configure-ip#disable-public If it is deemed that instance needs public IP, it is recommended to add restrictive Authorized Networks to limit allowed public connections to the instance. To configure authorized networks for a SQL instance, please refer to the URLs given below: For MySQL: https://cloud.google.com/sql/docs/mysql/authorize-networks For PostgreSQL: https://cloud.google.com/sql/docs/postgres/authorize-networks For SQL Server: https://cloud.google.com/sql/docs/sqlserver/authorize-networks
