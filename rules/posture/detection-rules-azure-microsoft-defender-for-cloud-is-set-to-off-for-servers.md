# Azure Microsoft Defender for Cloud is set to Off for Servers
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_CENTER_SETTINGS
Clouds: AZURE
FID: 60000508
FType: Azure Microsoft Defender for Cloud is set to Off for Servers
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-is-set-to-off-for-servers

## Description

Azure Virtual Machine instances lacking Microsoft Defender for Cloud protection represent a significant security risk. Disabling this crucial security service leaves servers vulnerable to various threats, including malware, unauthorized access, and data breaches. Microsoft Defender for Cloud offers essential security features such as vulnerability assessments, threat detection, and automated response capabilities for Virtual Machines. Disabling it removes these protections, increasing the attack surface and hindering incident response. Attackers could exploit this misconfiguration to gain unauthorized access, deploy ransomware, or exfiltrate sensitive data. The impact of this misconfiguration could be severe, resulting in data breaches, service disruptions, compliance violations, and significant financial losses. Enabling Microsoft Defender for Cloud is critical for maintaining a robust security posture and mitigating these risks. It provides a centralized platform for monitoring and managing the security of Virtual Machines, improving overall security and resilience. To remediate this issue, ensure Microsoft Defender for Cloud is enabled for all Azure Virtual Machines. Regularly review and update security settings within Microsoft Defender for Cloud to maintain optimal protection. Prioritize addressing any detected vulnerabilities and security alerts promptly. Consider implementing automated security monitoring and incident response processes.

## Remediation

Manual steps: Azure Security Center Settings - Manual remediation steps: Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' Click on the subscription name Select the 'Defender plans' Select 'Enable all Microsoft Defender for Cloud plans' if not already enabled On the line in the table for 'Servers' Select 'On' under Plan. Select 'Save'
