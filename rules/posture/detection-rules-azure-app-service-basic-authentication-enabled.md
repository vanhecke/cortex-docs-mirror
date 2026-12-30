# Azure App Service basic authentication enabled

ID: posture/detection-rules-azure-app-service-basic-authentication-enabled
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure App Services with basic authentication enabled present a significant security risk. Basic authentication creates isolated identity systems, lacking the centralized control and monitoring offered by integrated identity providers. App Service basic authentication relies on local credentials, bypassing centralized identity management like Azure Entra ID. This misconfiguration increases the risk of credential compromise and unauthorized access. Attackers could exploit weak or stolen credentials to gain access to the application and its underlying resources. A successful compromise via this misconfiguration could lead to data breaches, application disruption, and lateral movement within the Azure environment. Centralized identity management provides stronger authentication, enhanced auditing, and streamlined access control, reducing the attack surface and improving overall security posture. To mitigate this risk, disable basic authentication on all Azure App Services. Integrate with Azure Entra ID or a similar centralized identity provider for robust authentication and authorization. Regularly review and update access policies to maintain a strong security posture.

## Response

Manual steps: Azure App Service - Manual remediation steps: Log in to the Azure portal Navigate to App Services Click on the reported App Service Under 'Settings' section, Click on 'Configuration' Under the 'General settings' tab, scroll down to locate the two Basic Auth settings: Set the 'SCM Basic Auth Publishing Credentials' radio button to Off Set the 'FTP Basic Auth Publishing Credentials' radio button to Off At the top, click on 'Save' Click 'Continue' to save the changes
