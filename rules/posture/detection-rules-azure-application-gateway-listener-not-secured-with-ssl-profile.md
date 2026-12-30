# Azure Application Gateway listener not secured with SSL profile

ID: posture/detection-rules-azure-application-gateway-listener-not-secured-with-ssl-profile
Severity: Medium
Type: Detection
MITRE: T1600 (T1600) (T1600)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Application Gateways lacking SSL profiles present a significant security risk. Application Gateway listeners, without properly configured SSL profiles, allow unencrypted traffic. Unencrypted communication between clients and the gateway exposes sensitive data to interception and potential breaches. This misconfiguration enables eavesdropping on data transmitted to the application, leading to data exfiltration, unauthorized access, and potential compromises of sensitive business information. Attackers can intercept credentials, sensitive data, or manipulate communication without detection. The impact of this misconfiguration includes data breaches, loss of confidentiality and integrity, and reputational damage. Securing all Application Gateway listeners with SSL profiles is crucial for protecting sensitive data in transit, maintaining compliance, and mitigating the risk of various attacks. Encryption is paramount for ensuring data confidentiality and integrity. Implement and enforce the use of SSL profiles for all Application Gateway listeners. Regularly audit listener configurations to ensure all are secured with up-to-date and appropriately configured SSL profiles. Use strong cipher suites and regularly update certificates to maintain optimal security.

## Response

Manual steps: Azure Application Gateway - Manual remediation steps: Log in to Azure Portal and search for 'Application gateways'. Select 'Application gateways'. Click on reported Application gateway. Under 'Settings' select 'Listeners' from the left-side menu. Select the HTTPS listener. Check the 'Enable SSL Profile' box. Select the SSL profile you created (e.g., applicationGatewaySSLProfile) from the dropdown. If no profile exists, you'll need to create one first. Finish configuring the listener as needed. Click 'Add' to save the listener with the SSL profile.
