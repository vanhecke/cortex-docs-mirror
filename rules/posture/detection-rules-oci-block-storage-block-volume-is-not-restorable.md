# OCI Block Storage Block Volume is not restorable

ID: posture/detection-rules-oci-block-storage-block-volume-is-not-restorable
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Unrecoverable OCI Block Storage Block Volumes pose a significant data loss risk. A lack of restore capability for these volumes leaves critical data vulnerable to deletion, corruption, or ransomware attacks. OCI Block Storage allows creating block volumes, but these volumes might lack a defined restore mechanism. Without a restore point or backup, accidental deletion or a malicious attack could lead to irreversible data loss, resulting in business disruption and potential financial damage. This misconfiguration undermines data resilience and recovery capabilities. The impact of this misconfiguration is complete data loss for the affected Block Volumes, leading to service outages, potential regulatory non-compliance, and reputational damage. Implementing a robust backup and restore strategy is critical to ensure business continuity and data protection. A restorable Block Volume allows for recovery from various incidents, minimizing downtime and data loss. To mitigate this risk, establish a comprehensive backup and recovery solution for all OCI Block Volumes. Regularly verify backup functionality and ensure the existence of valid restore points.

## Response

Manual steps: OCI Block Storage Volume - Manual remediation steps: Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Click on Block Volume Backups from the Resources pane Click on Create Block Volume Backup (To create the back up)
