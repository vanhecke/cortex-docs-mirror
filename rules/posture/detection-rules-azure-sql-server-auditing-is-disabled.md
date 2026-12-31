# Azure SQL Server auditing is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SQL_SERVER
Clouds: AZURE
FID: 60000237
FType: Azure SQL Server auditing is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-sql-server-auditing-is-disabled

## Description

Azure SQL Servers lacking server-level auditing pose a significant security risk, hindering the detection of malicious activities and data breaches. Server-level auditing provides comprehensive logging of database events across all databases on a given server, irrespective of individual database auditing settings. Azure SQL Server auditing logs critical database actions. Disabling this feature prevents recording crucial events such as database modifications, schema changes, and login attempts. This lack of logging makes it difficult to detect and respond to intrusions, data exfiltration, or unauthorized access, increasing the organization's attack surface and potential for data loss. Without server-level auditing, identifying the root cause of security incidents is challenging, impacting incident response and remediation efforts. Comprehensive auditing allows security teams to effectively analyze suspicious activities, pinpoint threats, and conduct thorough post-incident investigations, significantly reducing the time to resolution and minimizing potential damage. This best practice ensures complete visibility into database activities. To mitigate this misconfiguration, enable server-level auditing on all Azure SQL Servers. Configure the audit to log successful and failed login attempts, along with database modifications. Regularly review audit logs to detect anomalous behavior and respond promptly to potential threats. Consider integrating audit logs with a Security Information and Event Management (SIEM) system for centralized monitoring and analysis.

## Remediation

Manual steps: Azure SQL Server - Manual remediation steps: Log in to the Azure Portal. Select 'SQL servers', and select the SQL server instance you want to modify. Select 'Auditing', and set the status to 'On'. 'Save' your changes.
