# Azure SQL Databases with disabled Email service and co-administrators for Threat Detection
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SQL_DATABASE
Clouds: AZURE
FID: 60000102
FType: Azure SQL Databases with disabled Email service and co-administrators for Threat Detection
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-sql-databases-with-disabled-email-service-and-co-administrators-for-threat-detection

## Description

Azure SQL Databases lacking email notifications for ADS Vulnerability Assessment scans represent a significant security risk. Failure to configure email notifications prevents timely awareness of identified vulnerabilities, delaying remediation efforts and increasing the window of opportunity for attackers. ADS Vulnerability Assessment provides crucial security insights by scanning for misconfigurations and potential threats within Azure SQL Databases. Disabling email notifications hinders the rapid identification of these issues. Consequently, critical vulnerabilities might remain undetected, potentially leading to data breaches, unauthorized access, or service disruptions. Attackers could exploit these undiscovered weaknesses to compromise the database. The impact of this misconfiguration is a delayed response to security threats, potentially resulting in compromised data, financial losses, reputational damage, and regulatory non-compliance. Prompt notification allows for faster remediation, minimizing the risk and impact of any vulnerabilities. Proactive security measures, such as timely notifications, are critical for maintaining the integrity and confidentiality of sensitive data. Enable email notifications for ADS Vulnerability Assessment scans within the Azure SQL Database settings. Configure the 'Also send email notifications to admins and subscription owners' setting to ensure that relevant personnel receive timely alerts about identified vulnerabilities. Regularly review and update the list of email recipients to reflect current team responsibilities.

## Remediation

Log in to Azure Portal Go to SQL databases (Left Panel) Choose the reported each DB instance Click on 'Microsoft Defender for Cloud' under 'Security' Click on '(Configure)' next to 'Microsoft Defender for SQL: Enabled at the server-level' In 'VULNERABILITY ASSESSMENT SETTINGS' section, Ensure 'Also send email notifications to admins and subscription owners' is checked 'Save' your changes
