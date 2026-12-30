# Azure Container Registry with anonymous authentication enabled

ID: posture/detection-rules-azure-container-registry-with-anonymous-authentication-enabled
Severity: High
Type: Detection
MITRE: T1078 (T1078) (T1078)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enabling anonymous authentication on Container Registries allows unauthenticated access to container images, posing a critical security misconfiguration that can lead to unauthorized retrieval or manipulation. An Azure Container Registry is a managed service for storing and managing container images. When anonymous authentication is enabled, it permits any user or system to pull images without credentials. This misconfiguration exposes container images to unauthorized parties, increasing the risk of image tampering, intellectual property theft, or introducing malicious code into the software supply chain, thereby compromising application integrity and confidentiality. The impact of this misconfiguration includes potential data exfiltration if sensitive information is embedded, integrity compromise through image manipulation, and reputational damage. Disabling anonymous authentication is a fundamental best practice to ensure only authorized entities access and interact with container images, enforcing strict access control and preventing unauthenticated operations against critical registry assets. To mitigate this risk, disable anonymous pull access on Container Registries. Enforce authentication solely through Azure Active Directory. This eliminates less secure access paths, centralizing control and accountability for image management.

## Response

Manual steps: Container Registry - Manual remediation steps: Currently, the Azure UI does not support disabling anonymous authentication for Azure Container Registries. To disable anonymous authentication, refer to the following link: https://learn.microsoft.com/en-us/azure/container-registry/anonymous-pull-access#disable-anonymous-pull-access
