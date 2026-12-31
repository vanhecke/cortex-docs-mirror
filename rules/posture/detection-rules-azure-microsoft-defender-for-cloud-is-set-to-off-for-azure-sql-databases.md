# Azure Microsoft Defender for Cloud is set to Off for Azure SQL Databases
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_CENTER_SETTINGS
Clouds: AZURE
FID: 60000509
FType: Azure Microsoft Defender for Cloud is set to Off for Azure SQL Databases
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-is-set-to-off-for-azure-sql-databases

## Description

Azure SQL Databases lacking Microsoft Defender for Cloud protection represent a significant security risk. Disabling this service leaves databases vulnerable to various attacks and compromises. Microsoft Defender for Cloud for Azure SQL Databases offers crucial security features, including threat detection, vulnerability assessment, and automated protection against malicious activities. Disabling this service eliminates these safeguards, increasing the likelihood of data breaches, unauthorized access, and data exfiltration. Attackers could exploit this misconfiguration to gain control of sensitive information. The impact of this misconfiguration is potentially severe, including data loss, regulatory fines, reputational damage, and financial losses. Enabling Microsoft Defender for Cloud for Azure SQL Databases is a critical best practice for maintaining a robust security posture and minimizing the risk of successful attacks. It enhances the overall security of your database environment by providing continuous monitoring and proactive protection. To remediate this, immediately enable Microsoft Defender for Cloud for all Azure SQL Databases. Regularly review and update security settings, ensuring all security features are enabled and functioning correctly. Consider implementing automated alerts for any future changes or disabling of this crucial security service.

## Remediation

Manual steps: Azure Security Center Settings - Manual remediation steps: Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' under 'Management' Click on the subscription name Select the 'Defender plans' Under Cloud Workload Protection (CWPP) go to 'Databases' and click on 'Select types' Go to 'Azure SQL Databases' and select 'On' Click on 'Continue' and select 'Save'
