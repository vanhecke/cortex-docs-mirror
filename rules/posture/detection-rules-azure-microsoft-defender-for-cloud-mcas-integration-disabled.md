# Azure Microsoft Defender for Cloud MCAS integration Disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_CENTER_SETTINGS
Clouds: AZURE
FID: 60000530
FType: Azure Microsoft Defender for Cloud MCAS integration Disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-mcas-integration-disabled

## Description

Microsoft Defender for Cloud's integration with Microsoft Defender for Cloud Apps (MCAS) is disabled, leaving the organization vulnerable to cloud application security threats. This misconfiguration prevents crucial security monitoring and control capabilities for cloud-based applications accessed by the organization. MCAS integration enhances Microsoft Defender for Cloud's ability to monitor and control access to Software as a Service (SaaS) applications. Disabling this integration limits visibility into application usage, data exposure risks, and potential threats originating from cloud apps. Attackers could exploit this lack of monitoring to gain unauthorized access to sensitive data or deploy malicious applications. The impact of this misconfiguration includes reduced visibility into cloud application security risks, increased exposure to data breaches, and hindered incident response capabilities. Enabling MCAS integration provides comprehensive threat protection, data loss prevention, and improved compliance posture. This enhances overall cloud security and reduces the organization's attack surface. To mitigate this, enable MCAS integration within Microsoft Defender for Cloud. Regularly review the MCAS configuration and policies to ensure ongoing protection. This proactive approach minimizes the risk of exploitation and maintains a strong security posture.

## Remediation

Manual steps: Azure Security Center Settings - Manual remediation steps: Log in to the Microsoft Defender portal (https://security.microsoft.com/) From the navigation pane, select System > Settings > Endpoints > General > Advanced features Toggle the 'Microsoft Defender for Cloud Apps' to On Select Save preferences Note: To enable this integration, you need permissions to manage security settings across cloud applications. The most appropriate role is Security Administrator.
