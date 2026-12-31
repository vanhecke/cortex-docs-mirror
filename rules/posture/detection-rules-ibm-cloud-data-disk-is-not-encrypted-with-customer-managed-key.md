# IBM Cloud data disk is not encrypted with customer managed key
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_BLOCK_STORAGE_VOLUME
Clouds: IBM_CLOUD
FID: 60000749
FType: IBM Cloud data disk is not encrypted with customer managed key
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-data-disk-is-not-encrypted-with-customer-managed-key

## Description

Data volumes attached to virtual server instances and encrypted with provider-managed keys rather than customer-managed keys leave application data at rest outside the organisation's cryptographic control. Data volumes typically carry the content an application exists to protect: database files, document stores, logs and backups. Provider-managed encryption means the platform generates, stores and rotates the key, so the account holder cannot schedule rotation, cannot revoke the key during a suspected compromise and cannot require a second approval before the key is destroyed. An attacker holding the platform permission to detach and reattach a volume can mount it on an instance they control and read its full contents, bypassing every access control enforced by the application that normally fronts the data. Without customer-managed keys there is no cryptographic erasure path, no independent record of key usage, and no way to prove to an auditor that key custody is separated from the workload. Data volumes also persist independently of the instances that use them, so copies linger after a workload is retired. Attach data volumes encrypted with a customer-managed key from a key management service and verify the volume reports that key. Apply rotation and dual-authorisation deletion to the key, restrict the permission to detach or reattach volumes, and remediate existing volumes using provider-managed encryption.

## Remediation

Manual steps: IBM Block Storage Volume - Manual remediation steps: The encryption type of a Block Storage volume is fixed when the volume is created and cannot be changed. A volume restored from a snapshot of a provider-managed volume is also provider-managed, so restoring from a snapshot does not remediate this finding. Log in to the IBM Cloud Console and navigate to 'VPC Infrastructure' > 'Block storage volumes'. Click 'Create'. Select the zone of the virtual server instance the reported volume is attached to, do not import from a snapshot, and under 'Encryption' select 'Key Protect' or 'Hyper Protect Crypto Services' together with the customer managed root key to use. Attach the new volume to the same virtual server instance from the instance details page under 'Storage volumes' > 'Attach'. Log in to the instance, format and mount the new volume, and copy the data from the reported volume at the file system level. Point the workload and its mount configuration at the new volume, then detach the reported volume. Delete the reported volume and any snapshots taken from it: https://cloud.ibm.com/docs/vpc?topic=vpc-managing-block-storage&interface=ui#delete For more information on customer managed encryption, see: https://cloud.ibm.com/docs/vpc?topic=vpc-vpc-encryption-about
