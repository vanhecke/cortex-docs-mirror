# Azure Microsoft Defender for Cloud Defender plans is set to Off
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_CENTER_SETTINGS
Clouds: AZURE
FID: 60000096
FType: Azure Microsoft Defender for Cloud Defender plans is set to Off
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-defender-plans-is-set-to-off

## Description

Azure Defender plans set to 'Off' represent a significant security misconfiguration. Disabling this crucial security service leaves Azure resources vulnerable to various threats. Azure Defender offers critical security features including threat detection, vulnerability assessment, and security recommendations. Deactivating it disables these protective capabilities, increasing the risk of successful attacks, data breaches, and compliance violations. Attackers could exploit this lack of protection to gain unauthorized access, potentially leading to data exfiltration or ransomware infections. The impact of this misconfiguration is substantial, ranging from compromised resources to regulatory non-compliance and significant financial losses. Enabling Azure Defender strengthens the security posture by providing proactive threat detection and response, thus minimizing the risk of successful attacks and data breaches. To mitigate this risk, immediately enable Azure Defender for all relevant Azure subscriptions and resources. Regularly review and update the Defender plans to ensure optimal protection and leverage its advanced security capabilities to identify and respond to threats promptly.

## Remediation

Manual steps: Azure Security Center Settings - Manual remediation steps: Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' under 'Management' Click on the subscription name Select the 'Defender plans' Select 'Enable all plans' and select the appropriate plan from the panel Select 'Save'
