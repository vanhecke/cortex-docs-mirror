# Azure Microsoft Defender for Cloud is set to Off for SQL servers on machines

ID: posture/detection-rules-azure-microsoft-defender-for-cloud-is-set-to-off-for-sql-servers-on-machines
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure SQL servers with Microsoft Defender for Cloud disabled represent a significant security risk. Disabling this crucial security service leaves SQL servers vulnerable to various attacks and compromises. Microsoft Defender for Cloud for SQL servers offers essential security features, including threat detection, vulnerability assessment, and security recommendations. Disabling it removes these protective layers, increasing the likelihood of successful exploits targeting SQL injection, data breaches, or unauthorized access. Attackers can leverage this misconfiguration to gain control of sensitive data or the entire server. The impact of this misconfiguration includes data loss, regulatory non-compliance, financial losses, and reputational damage. Enabling Microsoft Defender for Cloud strengthens the security posture of SQL servers, providing real-time threat detection and proactive security measures. It reduces the attack surface and minimizes the risk of successful breaches. To mitigate this, immediately enable Microsoft Defender for Cloud for all Azure SQL servers. Regularly review the security recommendations provided by the service and implement necessary hardening measures. Consider integrating the service's alerts into your Security Information and Event Management (SIEM) system for centralized monitoring and incident response.

## Response

Manual steps: Azure Security Center Settings - Manual remediation steps: Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' under 'Management' Click on the subscription name Select the 'Defender plans' Under Cloud Workload Protection (CWPP) go to 'Databases' and click on 'Select types' Go to 'SQL servers on machines' and select 'On' Click on 'Continue' and select 'Save'
