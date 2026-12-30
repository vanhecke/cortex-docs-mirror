# Azure Container Registry using the deprecated classic registry

ID: posture/detection-rules-azure-container-registry-using-the-deprecated-classic-registry
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Container Registries using the deprecated classic SKU pose a significant security risk. These registries lack the enhanced security features and management capabilities of the newer managed registries. The classic Azure Container Registry SKU offers limited security controls compared to the managed service. Its deprecation means Microsoft no longer provides security updates or support, leaving the registry vulnerable to exploits and attacks. Untrusted actors could potentially gain unauthorized access to container images, leading to data breaches or malware deployment. A misconfiguration of this type results in an increased attack surface and compromises the integrity and confidentiality of container images. Upgrading to a managed registry strengthens security posture by enabling features like network policies, role-based access control, and vulnerability scanning, mitigating potential threats. To remediate this misconfiguration, immediately upgrade all classic Azure Container Registries to the managed SKU. This involves migrating existing container images and configuring appropriate access controls within the new managed registry. Regularly review and update security settings to maintain a robust security posture.

## Response

Manual steps: Container Registry - Manual remediation steps: Log in to the Azure portal. Select 'All services' > 'Container Registries' Select the container registry you need to modify. Select 'Upgrade to managed registry'. Select 'OK' to confirm the upgrade.
