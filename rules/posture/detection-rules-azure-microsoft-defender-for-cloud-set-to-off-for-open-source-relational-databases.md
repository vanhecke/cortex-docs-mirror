# Azure Microsoft Defender for Cloud set to Off for Open-Source Relational Databases

ID: posture/detection-rules-azure-microsoft-defender-for-cloud-set-to-off-for-open-source-relational-databases
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Open-Source Relational Databases in Azure without enabled Microsoft Defender for Cloud represent a significant security risk. Disabling this security service leaves these databases vulnerable to various attacks and exploits. Azure Defender for Cloud for Open-Source Relational Databases offers crucial security features like threat detection and vulnerability assessments. Without it, attackers can potentially gain unauthorized access, leading to data breaches, data exfiltration, or complete database compromise. This lack of protection increases the risk of successful attacks and the associated financial and reputational damage. The impact of this misconfiguration includes increased exposure to malicious activities, data loss, and regulatory non-compliance. Enabling Azure Defender provides a proactive defense against sophisticated threats, ensuring the ongoing security and integrity of sensitive data stored within these databases. Proactive threat detection minimizes the impact of successful attacks. To mitigate this risk, immediately enable Microsoft Defender for Cloud for all Open-Source Relational Databases. Regularly review and update the security settings within Defender for Cloud to maintain optimal protection. Ensure that all alerts and notifications from the service are promptly investigated and addressed.

## Response

Manual steps: Azure Security Center Settings - Manual remediation steps: Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' Click on the subscription name Select the 'Defender plans' Click 'Select types >' in the row for 'Databases' Set the radio button next to 'Open-source relational databases' to 'On' Click on 'Save'
