# Azure Microsoft Defender for Cloud is set to Off for Storage

ID: posture/detection-rules-azure-microsoft-defender-for-cloud-is-set-to-off-for-storage
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Storage accounts with Microsoft Defender for Cloud disabled are vulnerable to various threats. Disabling this crucial security service leaves storage accounts exposed to unauthorized access, data breaches, and malicious activity. Microsoft Defender for Cloud for Storage provides essential security features like threat detection, vulnerability assessment, and data protection. Disabling it removes these safeguards, increasing the risk of exploitation through misconfigurations or attacks targeting weak security controls. Attackers could gain unauthorized access to sensitive data, potentially leading to data exfiltration or ransomware attacks. The impact of this misconfiguration includes data breaches, regulatory non-compliance, financial losses, and reputational damage. Enabling Microsoft Defender for Cloud for Storage is a critical security best practice that enhances the overall security posture of cloud storage resources by providing proactive threat detection and response capabilities. This helps to ensure the confidentiality, integrity, and availability of data. To mitigate this risk, immediately enable Microsoft Defender for Cloud for all Azure Storage accounts. Regularly review and update security settings to maintain optimal protection. Implement strong access controls and regularly monitor for suspicious activity. Prioritize security best practices to reduce exposure to threats and maintain a robust security posture.

## Response

Manual steps: Azure Security Center Settings - Manual remediation steps: Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' Click on the subscription name Select the 'Defender plans' Select 'Enable all Microsoft Defender for Cloud plans' if not already enabled On the line in the table for 'Storage' Select 'On' under Plan. Select 'Save'
