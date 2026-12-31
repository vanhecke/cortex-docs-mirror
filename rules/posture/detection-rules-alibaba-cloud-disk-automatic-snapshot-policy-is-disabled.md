# Alibaba Cloud disk automatic snapshot policy is disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_DISK
Clouds: ALIBABA_CLOUD
FID: 60000330
FType: Alibaba Cloud disk automatic snapshot policy is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-disk-automatic-snapshot-policy-is-disabled

## Description

Disabling the Alibaba Cloud disk automatic snapshot policy leaves cloud disks vulnerable to data loss from accidental deletion or malicious attacks. This lack of automated backups significantly increases the risk of data unavailability and potential business disruption. The automatic snapshot policy within Alibaba Cloud's Disk service configures scheduled backups of your cloud disks. Disabling this setting eliminates the automated protection against data loss. Without regular snapshots, recovering from accidental deletion, ransomware attacks, or other data corruption events becomes significantly more challenging and potentially impossible. The impact of this misconfiguration includes complete data loss, resulting in service outages, financial losses due to downtime, and potential reputational damage. Regular snapshots provide a reliable mechanism for data recovery, minimizing downtime and ensuring business continuity. Therefore, enabling the automatic snapshot policy is critical for data protection and resilience. To mitigate this risk, immediately enable the automatic snapshot policy for all Alibaba Cloud disks. Configure the snapshot schedule to meet your recovery point objective (RPO) and recovery time objective (RTO) requirements. Regularly review and test the restore process to ensure its effectiveness and validate data recoverability.

## Remediation

Manual steps: Alibaba ECS Disk - Manual remediation steps: To apply an automatic snapshot policy on the reported disk follow below URL: https://www.alibabacloud.com/help/doc-detail/25457.htm
