# Azure SQL databases Defender setting is set to Off
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SQL_DATABASE
Clouds: AZURE
FID: 60000080
FType: Azure SQL databases Defender setting is set to Off
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-sql-databases-defender-setting-is-set-to-off

## Description

Azure SQL databases with the Defender setting disabled represent a significant security risk. Disabling Azure Defender for SQL removes crucial threat detection and response capabilities. Azure Defender for SQL offers advanced threat protection, continuously monitoring for suspicious activities like SQL injection attempts, anomalous database access, and unusual behavior patterns. Without it, attackers can potentially exploit database misconfigurations or vulnerabilities undetected, leading to data breaches, unauthorized access, or database compromise. The impact of this misconfiguration is substantial, potentially resulting in data loss, regulatory non-compliance, and reputational damage. Maintaining Azure Defender for SQL enabled is crucial for proactively identifying and mitigating threats, minimizing the risk of successful attacks and ensuring database security. To remediate, immediately enable Azure Defender for SQL on all databases. Regularly review and adjust security alerts configurations to maintain optimal threat detection. Prioritize prompt investigation and remediation of any identified security alerts.

## Remediation

Manual steps: Azure SQL Database - Manual remediation steps: If Azure Defender is enabled at server level it will also be applied to all the database, regardless of the database Azure Defender settings. It is recommended that you enable only server-level Azure Defender settings. To enable auditing at server level: Log in to the Azure Portal Note down the reported SQL database and SQL server Select 'SQL servers', Click on the SQL server instance you wanted to modify Click on 'Microsoft Defender for Cloud' under 'Security' Click on 'Enable Microsoft Defender for SQL' It is recommended to avoid enabling Azure Defender in both server and database. If you want to enable different storage account, email addresses for scan and alert notifications or 'Advanced Threat Protection types' for a specific database that differ from the rest of the databases on the server. Then to enable auditing at database level by: Log in to the Azure Portal Note down the reported SQL database Select 'SQL databases', Click on the SQL database instance you wanted to modify Click on 'Microsoft Defender for Cloud' under 'Security' Click on 'Enable Microsoft Defender for SQL'
