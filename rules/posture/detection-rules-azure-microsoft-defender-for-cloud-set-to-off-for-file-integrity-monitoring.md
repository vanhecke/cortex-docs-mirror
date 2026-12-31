# Azure Microsoft Defender for Cloud set to Off for File Integrity Monitoring
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_CENTER_SETTINGS
Clouds: AZURE
FID: 60001473
FType: Azure Microsoft Defender for Cloud set to Off for File Integrity Monitoring
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-set-to-off-for-file-integrity-monitoring

## Description

Azure Microsoft Defender for Cloud's File Integrity Monitoring (FIM) being disabled presents a significant security risk. It allows attackers to stealthily modify critical system files without detection, potentially leading to data breaches or system compromise. File Integrity Monitoring, a feature within Azure Microsoft Defender for Cloud, continuously tracks changes to crucial system files on Virtual Machines. Disabling this setting prevents the system from detecting unauthorized alterations. This misconfiguration leaves the system vulnerable to attacks leveraging file manipulation, including malware installation or data exfiltration, as modifications go unnoticed. The impact of this misconfiguration is the inability to detect and respond to malicious file changes. This significantly increases the likelihood of successful attacks, potentially resulting in data loss, system downtime, and regulatory non-compliance. Enabling FIM provides early warning of suspicious activity, facilitating prompt remediation and minimizing the impact of successful attacks. To mitigate this risk, ensure File Integrity Monitoring is enabled for all relevant Virtual Machines within Azure Microsoft Defender for Cloud. Regularly review and update the FIM settings to maintain comprehensive protection against unauthorized file modifications.

## Remediation

Log in to the Azure portal Navigate to 'Microsoft Defender for Cloud' Under 'Management', select 'Environment Settings' Click on the subscription name Select the 'Defender plans' Click on 'Settings & monitoring' at the top In the table, find 'File Integrity Monitoring' and select 'On' under Plan Click 'Continue' in the top left Click 'Save'
