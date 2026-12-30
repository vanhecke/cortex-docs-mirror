# Azure App Service Web app doesn't use latest Java version

ID: posture/detection-rules-azure-app-service-web-app-doesn-t-use-latest-java-version
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure App Service web apps running outdated Java versions pose a significant security risk. Outdated Java installations lack critical security patches, making them vulnerable to known exploits and potentially leading to unauthorized access or data breaches. Azure App Services rely on the specified Java version for web app execution. Failing to utilize the latest version exposes applications to vulnerabilities exploited through outdated libraries and dependencies. Attackers could leverage these vulnerabilities to gain unauthorized access, execute malicious code, or exfiltrate sensitive data. The impact of this misconfiguration includes compromised applications, data breaches, and potential regulatory non-compliance. Maintaining the latest Java version ensures access to the most recent security patches, mitigating the risk of exploitation. Promptly updating to newer versions is crucial for protecting application integrity and data confidentiality. To mitigate this risk, implement automated updates for Java versions in Azure App Services. Regularly scan applications for outdated components and deploy updates as soon as they are available. Consider incorporating a change management process to approve and track all updates, minimizing disruptions while maintaining optimal security.

## Response

Manual steps: Azure App Service - Manual remediation steps: Log in to Azure console Go to App Services Click on the reported App Under Settings section, Click on Configuration Select General settings In Stack settings section, ensure that Stack is set with the latest Java version. Click on Save
