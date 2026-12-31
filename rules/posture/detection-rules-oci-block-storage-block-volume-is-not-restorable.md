# OCI Block Storage Block Volume is not restorable
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_BLOCK_STORAGE_VOLUME
Clouds: OCI
FID: 60000483
FType: OCI Block Storage Block Volume is not restorable
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-block-storage-block-volume-is-not-restorable

## Description

Unrecoverable OCI Block Storage Block Volumes pose a significant data loss risk. A lack of restore capability for these volumes leaves critical data vulnerable to deletion, corruption, or ransomware attacks. OCI Block Storage allows creating block volumes, but these volumes might lack a defined restore mechanism. Without a restore point or backup, accidental deletion or a malicious attack could lead to irreversible data loss, resulting in business disruption and potential financial damage. This misconfiguration undermines data resilience and recovery capabilities. The impact of this misconfiguration is complete data loss for the affected Block Volumes, leading to service outages, potential regulatory non-compliance, and reputational damage. Implementing a robust backup and restore strategy is critical to ensure business continuity and data protection. A restorable Block Volume allows for recovery from various incidents, minimizing downtime and data loss. To mitigate this risk, establish a comprehensive backup and recovery solution for all OCI Block Volumes. Regularly verify backup functionality and ensure the existence of valid restore points.

## Remediation

Manual steps: OCI Block Storage Volume - Manual remediation steps: Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Click on Block Volume Backups from the Resources pane Click on Create Block Volume Backup (To create the back up)
