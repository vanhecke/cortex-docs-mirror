# Azure Microsoft Defender for Cloud is set to Off for App Service
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_CENTER_SETTINGS
Clouds: AZURE
FID: 60000507
FType: Azure Microsoft Defender for Cloud is set to Off for App Service
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-is-set-to-off-for-app-service

## Description

Azure App Service instances with Microsoft Defender for Cloud disabled represent a significant security risk. Disabling this crucial security service leaves applications vulnerable to various threats. Microsoft Defender for Cloud for App Service provides essential security features, including threat detection, vulnerability assessment, and security recommendations. Its deactivation prevents proactive threat identification and response, potentially allowing attackers to exploit misconfigurations or vulnerabilities, leading to data breaches, service disruptions, or complete compromise of the application. The impact of this misconfiguration is substantial, ranging from compromised sensitive data to complete application unavailability. Maintaining a robust security posture is paramount; Microsoft Defender for Cloud offers critical protection against modern cyber threats and significantly reduces the attack surface. To mitigate this risk, immediately enable Microsoft Defender for Cloud for all App Service instances. Regularly review security alerts and recommendations provided by the service. Implement a robust security monitoring system to detect and respond to any suspicious activity promptly.

## Remediation

Manual steps: Azure Security Center Settings - Manual remediation steps: Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' Click on the subscription name Select the 'Defender plans' Select 'Enable all Microsoft Defender for Cloud plans' if not already enabled On the line in the table for 'App Service' Select 'On' under Plan. Select 'Save'
