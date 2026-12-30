# Azure Storage Account with Sensitive Data Allows Cross-Tenant Replication

ID: posture/detection-rules-azure-storage-account-with-sensitive-data-allows-cross-tenant-replication
Severity: Medium
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects encryption keys that are used to protect sensitive data assets but do not have rotation enabled. Regularly rotating encryption keys helps prevent long-term exposure and limits the impact in the event of key compromise. Stale keys are a common target in ransomware attacks, as attackers may exploit long-lived credentials to maintain persistent access or to encrypt data with a compromised key. Organizations should enforce automatic key rotation policies to enhance the security of encrypted data.

## Response

Manual steps: Azure Storage Account - Disable object replication across Microsoft Entra tenants: Navigate to the Storage accounts page in the Azure portal. Select the Storage account {entity}. On the left panel, expand Data management and choose Object replication. On the Advanced settings tab, uncheck "Allow cross-tenant replication" and click OK.
