# Azure Logic app using insecure TLS version

ID: posture/detection-rules-azure-logic-app-using-insecure-tls-version
Severity: Medium
Type: Detection
MITRE: T1600 (T1600) (T1600)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Logic Apps using TLS versions lower than 1.2 present a significant security risk. Insecure TLS versions are susceptible to various attacks, compromising data confidentiality and integrity. Azure Logic Apps rely on secure communication channels for reliable operation. Using outdated TLS versions exposes these apps to man-in-the-middle attacks, data breaches, and session hijacking. Attackers can exploit weaknesses in older protocols to intercept or modify data transmitted between the Logic App and other services. Exploiting this misconfiguration could lead to unauthorized access to sensitive data processed by the Logic App, service disruption, or complete application compromise. Maintaining strong encryption through TLS 1.2 or higher is critical for data protection and application security. To mitigate this, ensure all Azure Logic Apps utilize TLS 1.2 or a higher version. Regularly review and update Logic App configurations to reflect current security best practices.

## Response

Manual steps: Azure App Service - Manual remediation steps: Log in to Azure portal Navigate to Logic apps Click on the reported Logic app Under 'Setting' section, click on 'Configuration' Under 'General settings' tab, Set 'Minimum Inbound TLS Version' to '1.2' or higher. Click on 'Save'
