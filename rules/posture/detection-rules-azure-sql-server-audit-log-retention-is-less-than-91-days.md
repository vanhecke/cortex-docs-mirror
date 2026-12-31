# Azure SQL Server audit log retention is less than 91 days
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SQL_SERVER
Clouds: AZURE
FID: 60000241
FType: Azure SQL Server audit log retention is less than 91 days
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-sql-server-audit-log-retention-is-less-than-91-days

## Description

Insufficient audit log retention in Azure SQL Servers allows attackers to evade detection. Attackers might delete audit logs to cover their tracks after compromising the system. Azure SQL Server audit logs track database activity. Setting a retention period shorter than 90 days limits the ability to investigate past incidents and identify security breaches, potentially hindering incident response and compliance efforts. Short retention periods make it easier for malicious actors to remain undetected. A misconfiguration resulting in insufficient audit log retention leaves organizations vulnerable to data breaches, regulatory non-compliance, and prolonged security incidents. Maintaining extended audit logs enables comprehensive security monitoring, improved threat detection, and facilitates thorough post-incident analysis for better security posture. To mitigate this risk, configure Azure SQL Server audit logs to retain data for at least 90 days, ideally longer. Regularly review and adjust the retention policy based on organizational needs and compliance requirements. Ensure audit logs are securely stored and protected from unauthorized access or deletion.

## Remediation

Manual steps: Azure SQL Server - Manual remediation steps: Log in to the Azure Portal Navigate to 'SQL servers' dashboard Select the SQL server instance you want to modify Select 'Auditing', and verify that 'Enable Azure SQL Auditing' is set If Storage is selected, expand 'Advanced properties' Set the Retention (days) setting is greater than 90 days or 0 for unlimited retention. Click on 'Save'
