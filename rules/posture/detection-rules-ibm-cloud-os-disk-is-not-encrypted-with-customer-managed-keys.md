# IBM Cloud OS disk is not encrypted with customer managed keys
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_BLOCK_STORAGE_VOLUME
Clouds: IBM_CLOUD
FID: 60000748
FType: IBM Cloud OS disk is not encrypted with customer managed keys
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-os-disk-is-not-encrypted-with-customer-managed-keys

## Description

Boot volumes attached to virtual server instances and encrypted with provider-managed keys rather than customer-managed keys leave the operating system disk outside the organisation's cryptographic control. The boot volume holds the operating system, installed software, configuration files and frequently the credentials and tokens an instance uses to reach other services. With provider-managed encryption the platform owns the key lifecycle entirely, so the account holder cannot rotate on a defined schedule, cannot revoke access during an incident and cannot apply deletion safeguards. An attacker with permission to detach the volume and reattach it to an instance they control reads the full filesystem, recovering secrets that were never intended to leave the host. Loss of key custody removes cryptographic erasure as a response option: destroying a key cannot render the disk unreadable, so decommissioning depends entirely on the platform honouring a delete request. Key usage is also not independently auditable, so abnormal access to the volume's key leaves no trace the organisation can inspect. Provision boot volumes with a customer-managed key held in a key management service, and confirm the attachment reports that key. Enforce rotation and dual-authorisation deletion on the key, limit who may detach or reattach volumes, and migrate existing boot volumes still using provider-managed encryption.

## Remediation

Manual steps: IBM Block Storage Volume - Manual remediation steps: The encryption type of a boot volume is fixed when the virtual server instance is created and cannot be changed. A boot volume restored from a snapshot of a provider-managed volume is also provider-managed, so restoring from a snapshot does not remediate this finding. Log in to the IBM Cloud Console and navigate to 'VPC Infrastructure' > 'Virtual server instances'. Click 'Create'. Select a stock or custom image (not a snapshot of the reported boot volume). Under 'Boot volume', click 'Edit' and under 'Encryption' select 'Key Protect' or 'Hyper Protect Crypto Services' together with the customer managed root key to use. Rebuild the workload on the new instance, and move any data volumes from the reported instance to it. Once the new instance is in service, delete the reported instance together with its boot volume, and delete any snapshots taken from that boot volume: https://cloud.ibm.com/docs/vpc?topic=vpc-managing-virtual-server-instances&interface=ui Note: Deleting a virtual server instance is irreversible. Back up any required data before deleting it. For more information on customer managed encryption, see: https://cloud.ibm.com/docs/vpc?topic=vpc-vpc-encryption-about
