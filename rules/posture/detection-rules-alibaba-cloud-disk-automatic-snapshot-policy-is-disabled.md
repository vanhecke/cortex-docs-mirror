# Alibaba Cloud disk automatic snapshot policy is disabled

ID: posture/detection-rules-alibaba-cloud-disk-automatic-snapshot-policy-is-disabled
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Disabling the Alibaba Cloud disk automatic snapshot policy leaves cloud disks vulnerable to data loss from accidental deletion or malicious attacks. This lack of automated backups significantly increases the risk of data unavailability and potential business disruption. The automatic snapshot policy within Alibaba Cloud's Disk service configures scheduled backups of your cloud disks. Disabling this setting eliminates the automated protection against data loss. Without regular snapshots, recovering from accidental deletion, ransomware attacks, or other data corruption events becomes significantly more challenging and potentially impossible. The impact of this misconfiguration includes complete data loss, resulting in service outages, financial losses due to downtime, and potential reputational damage. Regular snapshots provide a reliable mechanism for data recovery, minimizing downtime and ensuring business continuity. Therefore, enabling the automatic snapshot policy is critical for data protection and resilience. To mitigate this risk, immediately enable the automatic snapshot policy for all Alibaba Cloud disks. Configure the snapshot schedule to meet your recovery point objective (RPO) and recovery time objective (RTO) requirements. Regularly review and test the restore process to ensure its effectiveness and validate data recoverability.

## Response

Manual steps: Alibaba ECS Disk - Manual remediation steps: To apply an automatic snapshot policy on the reported disk follow below URL: https://www.alibabacloud.com/help/doc-detail/25457.htm
