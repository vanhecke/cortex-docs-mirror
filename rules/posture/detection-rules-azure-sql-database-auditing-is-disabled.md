# Azure SQL database auditing is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SQL_DATABASE
Clouds: AZURE
FID: 60000083
FType: Azure SQL database auditing is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-sql-database-auditing-is-disabled

## Description

Azure SQL databases without auditing enabled are susceptible to unauthorized data access and modification. Lack of auditing prevents detection of malicious activities, data breaches, and insider threats. The Azure SQL Database Auditing feature logs database events to designated storage locations. Disabling auditing eliminates this crucial security control. Without audit logs, attackers can manipulate data undetected, potentially leading to data loss, regulatory non-compliance, and reputational damage. A misconfigured Azure SQL database without auditing exposes sensitive data to unauthorized access and modification. Comprehensive auditing provides a detailed record of database activity, enabling timely detection and response to security incidents. It also supports compliance efforts by providing an auditable trail. Enable Azure SQL Database auditing for all databases. Configure audit logs to write to a secure storage location, such as Azure Storage or Log Analytics. Regularly review audit logs to identify and investigate suspicious activity. Restrict access to audit log storage to authorized personnel only.

## Remediation

If server auditing is enabled, it always applies to the database. The database will be audited, regardless of the database auditing settings. It is recommended that you enable only server-level auditing and leave the database-level auditing disabled for all databases. To enable auditing at server level: Log in to the Azure Portal Note down the reported SQL database and SQL server Select 'SQL servers', Click on the SQL server instance you wanted to modify Select 'Auditing' under 'Security' section, and set the status to 'On' and choose any Audit log destinations. Click on 'Save' It is recommended to avoid enabling both server auditing and database blob auditing together, unless: If you want to use a different storage account, retention period or Log Analytics Workspace for a specific database or want to use for audit event types or categories for a specific database that differ from the rest of the databases on the server. To enable auditing at database level: Log in to the Azure Portal Note down the reported SQL database Select 'SQL databases', Click on the SQL database instance you wanted to modify Select 'Auditing' under 'Security' section, and set the status to 'On' and choose any Audit log destinations. Click on 'Save'
