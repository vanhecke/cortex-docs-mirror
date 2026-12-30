# Azure Recovery Services vault is not configured with managed identity

ID: posture/detection-rules-azure-recovery-services-vault-is-not-configured-with-managed-identity
Severity: Medium
Type: Detection
MITRE: T1552 (T1552) (T1552)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Recovery Services vaults lacking managed identities present a significant security risk. Unsecured vaults increase the likelihood of unauthorized access and data breaches. Recovery Services vaults rely on authentication for various operations. Without a managed identity, secrets or service principals are often used, increasing the risk of compromised credentials leading to unauthorized access, data exfiltration, or vault manipulation by malicious actors. This misconfiguration bypasses the security benefits of Azure AD authentication. The impact of this misconfiguration includes data breaches, unauthorized modifications to backup configurations, and potential ransomware attacks targeting recovery data. Implementing managed identities eliminates the need to store sensitive credentials within the application, reducing the attack surface and improving security posture. To remediate this, configure a system-assigned or user-assigned managed identity for each Recovery Services vault. Regularly review and audit assigned identities, ensuring only necessary permissions are granted. Utilize least privilege principles when configuring these identities.

## Response

Manual steps: Azure Recovery Service Vault - Manual remediation steps: Log in to the Azure portal Navigate to Recovery Services vaults dashboard Click on the reported Recovery Services vault Under Setting section, Click on 'Identity' Configure either 'System assigned' or 'User assigned' managed identity based on your requirement. Click on 'Save'
