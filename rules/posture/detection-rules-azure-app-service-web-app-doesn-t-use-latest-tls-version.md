# Azure App Service Web app doesn't use latest TLS version

ID: posture/detection-rules-azure-app-service-web-app-doesn-t-use-latest-tls-version
Severity: Medium
Type: Detection
MITRE: T1600 (T1600) (T1600)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure App Service web apps configured with outdated TLS versions are susceptible to attacks. Failing to utilize the latest TLS protocol leaves applications vulnerable to exploits targeting known vulnerabilities in older versions. Azure App Service provides settings to configure the minimum TLS version accepted by web apps. Using outdated versions like TLS 1.0 or 1.1 exposes applications to eavesdropping, man-in-the-middle attacks, and data breaches. Attackers can exploit known weaknesses in these older protocols to intercept sensitive data or compromise the application. The impact of this misconfiguration includes data breaches, loss of sensitive information, and reputational damage. Implementing the latest TLS version ensures strong encryption and protects against known vulnerabilities, maintaining data confidentiality and integrity. Proactive patching is essential for mitigating security risks and maintaining compliance. To remediate, configure each Azure App Service web app to require at least TLS 1.2 or higher. Regularly review and update TLS settings to ensure the use of the latest secure protocols. This proactive approach enhances the overall security posture and minimizes the risk of exploitation.

## Response

Manual steps: Azure App Service - Manual remediation steps: Log in to the Azure portal Navigate to App Services Click on the reported App Under "Settings" section, Click on "Configuration" In "Platform Settings", Set "Minimum Inbound TLS Version" to "1.2" or "1.3" Click on "Save" icon at the top Click "Continue" to save the changes
