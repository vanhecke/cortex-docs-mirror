# Azure SQL Database with Auditing Retention less than 90 days
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SQL_DATABASE
Clouds: AZURE
FID: 60000082
FType: Azure SQL Database with Auditing Retention less than 90 days
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-sql-database-with-auditing-retention-less-than-90-days

## Description

Azure SQL Databases with auditing retention periods shorter than 90 days present a significant security risk. Insufficient audit log retention hinders effective investigation of security incidents and compliance violations. Azure SQL Database auditing logs activity within the database. A short retention period limits the window for detecting and responding to malicious activity such as data breaches or unauthorized access. Attackers could exploit this by remaining undetected for extended periods, potentially exfiltrating sensitive data before their actions are discovered. Compromised audit logs severely hamper incident response and forensic analysis. Maintaining at least 90 days of audit data allows security teams to thoroughly investigate suspicious events, identify attack vectors, and implement effective remediation strategies. This aligns with regulatory requirements and best practices for maintaining a robust security posture. To mitigate this risk, ensure all Azure SQL Databases have an audit retention policy of at least 90 days. Disable database-level auditing, relying instead on server-level auditing to maintain a comprehensive audit trail. Regularly review and adjust retention policies based on organizational needs and regulatory compliance mandates.

## Remediation

If server auditing is enabled, it always applies to the database. The database will be audited, regardless of the database auditing settings. It is recommended that you enable only server-level auditing setting and leave the database-level auditing disabled for all databases. To configure the Server level audit setting: Log in to the Azure Portal Go to SQL servers Choose the reported each DB server Select 'Auditing', and verify that 'Enable Azure SQL Auditing' is set If Storage is selected, expand 'Advanced properties' Set the Retention (days) setting is greater than 90 days or 0 for unlimited retention. Note: The default value for the retention period is 0 (unlimited retention). Click on 'Save' It is recommended to avoid enabling both server auditing and database blob auditing together, unless; If you want to use a different storage account, retention period or Log Analytics Workspace for a specific database or want to use for audit event types or categories for a specific database that differ from the rest of the databases on the server. To configure the Database level audit setting: Log in to the Azure Portal Go to SQL databases Choose the reported each DB Select 'Auditing', and verify that 'Enable Azure SQL Auditing' is set If Storage is selected, expand 'Advanced properties' Set the Retention (days) setting is greater than 90 days or 0 for unlimited retention. Note: The default value for the retention period is 0 (unlimited retention). Click on 'Save'
