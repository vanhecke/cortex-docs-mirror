# Azure Application Gateway is configured with SSL policy having TLS version 1.1 or lower

ID: posture/detection-rules-azure-application-gateway-is-configured-with-ssl-policy-having-tls-version-1-1-or-lower
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Application Gateways configured with SSL policies using TLS versions 1.1 or lower present a significant security risk. These older TLS versions are vulnerable to known exploits, potentially allowing attackers to intercept sensitive data. Application Gateways manage secure communication for web applications. Using outdated TLS versions weakens encryption, increasing the likelihood of man-in-the-middle attacks, data breaches, and unauthorized access. Failing to update to modern TLS protocols exposes applications and data to compromise. The impact of this misconfiguration could be severe, resulting in data breaches, loss of customer trust, regulatory fines, and reputational damage. Modern TLS versions (TLS 1.2 and above) offer stronger encryption and protection against known vulnerabilities, ensuring the confidentiality and integrity of data transmitted through the Application Gateway. To mitigate this risk, update all Application Gateways to use TLS 1.2 or a higher version as the minimum protocol in their SSL policies. Leverage predefined Azure policies offering TLS 1.2 or greater whenever possible. Regularly review and update SSL policies to incorporate the latest security best practices. For more details: https://docs.microsoft.com/en-us/azure/application-gateway/application-gateway-ssl-policy-overview

## Response

To set the SSL policy with TLSv1.2 or more, refer below URL: https://docs.microsoft.com/en-us/azure/application-gateway/application-gateway-configure-listener-specific-ssl-policy
