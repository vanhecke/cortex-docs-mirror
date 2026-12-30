# Azure Container Registry with ARM audience token authentication enabled

ID: posture/detection-rules-azure-container-registry-with-arm-audience-token-authentication-enabled
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Container Registries configured to permit ARM audience tokens for authentication present a significant security misconfiguration, expanding potential access vectors beyond dedicated registry tokens. Enabling ARM audience token authentication on a Container Registry allows tokens intended for various broader Azure services to authenticate. This setting broadens the authentication surface, potentially permitting compromised tokens from other services to gain access to the registry. Such a scenario could lead to an attacker exploiting a misconfigured token to perform unauthorized operations, including pushing malicious images or pulling sensitive ones. The impact of this misconfiguration could range from unauthorized access to container images, potential for supply chain attacks by injecting malicious code, to data exfiltration. Adhering to the best practice of disabling ARM audience tokens ensures that only explicitly designated Azure Container Registry audience tokens are valid, enforcing a stricter, more secure authentication boundary. To mitigate this risk, it is imperative to disable ARM audience token authentication for all Azure Container Registries. This action restricts access exclusively to tokens issued for Container Registry-specific operations, thereby significantly reducing the attack surface and enhancing the overall security posture.

## Response

Manual steps: Container Registry - Manual remediation steps: To disable ARM audience tokens for Azure Container Registries, refer to the following link: https://learn.microsoft.com/en-us/azure/container-registry/container-registry-disable-authentication-as-arm#assign-a-built-in-policy-definition-to-disable-arm-audience-token-authentication---azure-portal
