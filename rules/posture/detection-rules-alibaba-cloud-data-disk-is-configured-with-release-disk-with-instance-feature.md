# Alibaba Cloud data disk is configured with release disk with instance feature
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_DISK
Clouds: ALIBABA_CLOUD
FID: 60000329
FType: Alibaba Cloud data disk is configured with release disk with instance feature
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-data-disk-is-configured-with-release-disk-with-instance-feature

## Description

Data disks on Alibaba Cloud configured with the 'release disk with instance' feature risk irreversible data loss due to accidental or malicious deletion. This misconfiguration allows for unintentional data removal, impacting business operations and potentially violating data regulations. The 'release disk with instance' feature on Alibaba Cloud data disks allows the disk to be deleted automatically when the associated instance is terminated. Disabling this feature prevents accidental data loss during instance decommissioning or attacks targeting instance termination. An attacker could exploit this setting to delete critical data, leading to significant service disruption and data breaches. The impact of this misconfiguration is irreversible data loss, potentially resulting in financial losses, reputational damage, and legal consequences. Maintaining data integrity is crucial for business continuity and compliance. Therefore, disabling the feature ensures that data disks remain intact even after instance termination, mitigating the risk of accidental or malicious data deletion. To remediate this misconfiguration, disable the 'release disk with instance' feature for all data disks. Regularly review and audit data disk configurations to ensure this setting remains disabled. Implement robust access controls and monitoring to detect and prevent unauthorized instance termination attempts.

## Remediation

Manual steps: Alibaba ECS Disk - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, click on 'Block Storage' which is under 'Storage & Snapshots' Select the reported data disk Select 'More Operations' and click on 'Edit Attributes' On 'Modify Disk Attributes' popup window, Uncheck 'Release Disk with Source Instance' checkbox Click on 'Confirm'
