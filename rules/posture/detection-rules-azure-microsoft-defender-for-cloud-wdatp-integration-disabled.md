# Azure Microsoft Defender for Cloud WDATP integration Disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_CENTER_SETTINGS
Clouds: AZURE
FID: 60000529
FType: Azure Microsoft Defender for Cloud WDATP integration Disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-wdatp-integration-disabled

## Description

Azure Virtual Machines lacking integration with Microsoft Defender for Cloud's Microsoft Defender for Endpoint (WDATP) exposes them to increased risk. Microsoft Defender for Cloud's WDATP integration enhances threat detection and response capabilities for Virtual Machines. Disabling this integration prevents Microsoft Defender for Cloud from receiving crucial endpoint security data, hindering its ability to identify and respond to malware, ransomware, and other threats. Attackers could exploit this lack of visibility to compromise Virtual Machines undetected. Without WDATP integration, Microsoft Defender for Cloud's security posture assessment is incomplete, leading to a weakened overall security posture and reduced ability to proactively mitigate risks. Enabling this integration provides comprehensive security monitoring and automated responses, significantly improving threat detection and reducing the impact of successful attacks. Enable WDATP integration within Microsoft Defender for Cloud for all Azure Virtual Machines. Regularly review and update the Microsoft Defender for Cloud configuration to ensure this integration remains active and effective.

## Remediation

Manual steps: Azure Security Center Settings - Manual remediation steps: Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' under 'Management' Click on the subscription name Select the 'Defender plans' Click on 'Settings & monitoring' at the top Go to 'Endpoint protection' and toggle it to 'On' Click on 'Continue' and select 'Save'
