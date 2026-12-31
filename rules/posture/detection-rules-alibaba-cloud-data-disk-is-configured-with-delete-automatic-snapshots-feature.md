# Alibaba Cloud data disk is configured with delete automatic snapshots feature
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_DISK
Clouds: ALIBABA_CLOUD
FID: 60000331
FType: Alibaba Cloud data disk is configured with delete automatic snapshots feature
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-data-disk-is-configured-with-delete-automatic-snapshots-feature

## Description

Disabling the automatic deletion of snapshots for Alibaba Cloud data disks prevents irreversible data loss from accidental or malicious actions. This misconfiguration exposes sensitive data to unauthorized access and deletion. Alibaba Cloud data disks offer a feature to automatically delete snapshots upon disk release. Disabling this feature ensures that snapshots, containing backups of disk data, persist even after the disk is released. Failure to disable this setting allows malicious actors or accidental actions to permanently delete snapshots, leading to data loss and potential business disruption. The impact of this misconfiguration is the complete and irreversible loss of data stored within the affected snapshots. Maintaining snapshots provides a crucial recovery mechanism in case of accidental deletion, malware attacks, or other data loss events. Therefore, retaining snapshots is vital for data protection and business continuity. To mitigate this risk, explicitly disable the "delete automatic snapshots" feature for all Alibaba Cloud data disks. Regularly review and audit disk configurations to ensure this setting remains disabled. Implement robust change management processes to prevent accidental modification of this critical setting.

## Remediation

Manual steps: Alibaba ECS Disk - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, click on 'Block Storage' which is under 'Storage & Snapshots' Select the reported disk Select 'More Operations' and click on 'Edit Attributes' On 'Modify Disk Attributes' popup window, uncheck 'Delete Automatic Snapshots While Releasing Disk' checkbox Click on 'Confirm'
