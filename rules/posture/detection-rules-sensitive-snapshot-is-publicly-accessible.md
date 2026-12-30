# Sensitive Snapshot Is Publicly Accessible

ID: posture/detection-rules-sensitive-snapshot-is-publicly-accessible
Severity: High
Type: Detection
MITRE: T1078 (T1078) (T1078)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects sensitive snapshots that are configured with public access. Snapshots typically contain complete backups of critical resources and sensitive information, making them highly valuable targets for attackers. Public exposure of such snapshots can enable unauthorized data exfiltration, cloning of environments, and other malicious activities. All snapshots containing sensitive data should be tightly controlled, with access limited to trusted identities and internal organizational use only.

## Response

Manual steps: RDS Database Snapshot - Revoke Public Access to RDS Database Snapshot: Navigate to the Amazon RDS console. In the left-hand menu, choose Snapshots and select the database snapshot {entity}. Click on the Actions button on the top right. Click on Share snapshot. Under DB snapshot visibility, if set to Public, change it to Private. Click Save to update the permissions. EBS Snapshot - Revoke Public Access to EBS Snapshot: Navigate to the Amazon EC2 console. In the left-hand menu, under Elastic Block Store, choose Snapshots. Select the snapshot {entity}. Choose the Snapshot settings tab. Click on Modify permissions. If Public is enabled under Shared with, uncheck or remove it. Click Modify permissions to save the updated settings.
