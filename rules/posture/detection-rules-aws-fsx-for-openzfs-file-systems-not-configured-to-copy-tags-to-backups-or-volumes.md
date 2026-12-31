# AWS FSx for OpenZFS file systems not configured to copy tags to backups or volumes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_FSX_FILE_SYSTEM
Clouds: AWS
FID: 60000978
FType: AWS FSx for OpenZFS file systems not configured to copy tags to backups or volumes
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-fsx-for-openzfs-file-systems-not-configured-to-copy-tags-to-backups-or-volumes

## Description

AWS FSx for OpenZFS file systems lacking tag propagation to backups and volumes present a significant security risk. This misconfiguration hinders consistent security policy enforcement and data tracking across the entire data lifecycle. AWS FSx for OpenZFS allows tagging of file systems for organization and management. However, if tags aren't copied to backups and volumes, consistent access control becomes difficult to maintain. Untrusted users might gain access to sensitive data through improperly secured backups or volumes without proper tagging for identification and authorization. This can lead to data breaches or unauthorized modifications. The impact of this misconfiguration includes difficulty in identifying and managing sensitive data across backups and volumes. Lack of consistent tagging makes auditing and compliance efforts significantly more challenging, increasing the risk of data leakage and non-compliance. Proper tag propagation ensures consistent access control and simplifies security management. To mitigate this, explicitly configure your AWS FSx for OpenZFS file systems to copy tags to backups and volumes during creation. Regularly audit configurations to ensure this setting remains enabled. Employ robust tagging strategies that align with your organization's security and compliance policies.

## Remediation

Manual steps: Amazon FSX File System - Manual remediation steps: To configure an AWS FSx for OpenZFS file system to copy tags to backups and volumes, perform following actions: Sign in to your AWS account and Open the Amazon FSx console. In the left navigation pane, choose 'File systems', and then choose the FSx for OpenZFS file system that is reported. For 'Actions', choose 'Update tags preferences'. The Update tags preferences dialog box displays. For 'Copy tags to backups', select 'Enabled' to copy tags from the file system to any backup thats taken. For 'Copy tags to volumes', select 'Enabled' to copy tags from the file system to any volume that you create. Choose Update to update the file system with your changes.
