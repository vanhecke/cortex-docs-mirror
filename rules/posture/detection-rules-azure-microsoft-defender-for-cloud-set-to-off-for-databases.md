# Azure Microsoft Defender for Cloud set to Off for Databases
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_CENTER_SETTINGS
Clouds: AZURE
FID: 60000846
FType: Azure Microsoft Defender for Cloud set to Off for Databases
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-set-to-off-for-databases

## Description

Azure Defender for Cloud's Database protection is disabled, leaving databases vulnerable to various threats. Azure Defender for Cloud offers crucial security features for databases, including threat detection and response capabilities. Disabling this service removes these protections, increasing the risk of data breaches, unauthorized access, and malicious activities targeting databases. Attackers could exploit this misconfiguration to gain control of sensitive data or disrupt database operations. The impact of this misconfiguration is significant, potentially resulting in data loss, regulatory non-compliance, financial losses, and reputational damage. Enabling Azure Defender for Databases ensures continuous monitoring and threat detection, minimizing the risk of successful attacks and providing early warnings of suspicious activities. Proactive threat detection is paramount for maintaining data integrity and security. To mitigate this, immediately enable Azure Defender for Cloud's protection for databases. Regularly review and update the security settings to ensure the effectiveness of the protection. Implement a robust security posture management strategy to monitor the status of security features and promptly address any misconfigurations.

## Remediation

Manual steps: Azure Security Center Settings - Manual remediation steps: Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' Click on the subscription name Select the 'Defender plans' Set 'Databases' Status to 'On' Click on 'Save'
