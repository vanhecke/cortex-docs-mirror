# IBM Cloud unattached disk is not encrypted with customer managed key
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_BLOCK_STORAGE_VOLUME
Clouds: IBM_CLOUD
FID: 60000750
FType: IBM Cloud unattached disk is not encrypted with customer managed key
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-unattached-disk-is-not-encrypted-with-customer-managed-key

## Description

Unattached Block Storage volumes encrypted with provider-managed keys rather than customer-managed keys retain readable data while falling outside both the organisation's cryptographic control and its routine monitoring of running workloads. A volume with no attachments still holds everything written to it before it was detached, yet it is no longer associated with any instance whose access controls, logging or endpoint protection would govern it. Provider-managed encryption leaves key custody entirely with the platform, so the data cannot be made inaccessible by revoking or destroying a key. An attacker with permission to attach volumes can mount an orphaned disk to an instance they control and read its contents directly, with none of the application-level controls that protected the data when the volume was in service. Orphaned volumes are rarely reviewed, so exposure persists indefinitely and grows as workloads are decommissioned. Because the volume is idle, unusual access attracts little attention, and the organisation cannot demonstrate that retired data was cryptographically retired with it. Encrypt volumes with a customer-managed key from a key management service so protection persists after detachment. Review unattached volumes on a schedule, delete those no longer required, and restrict the permission to attach volumes to instances. Where a volume must be retained for later use, record its owner and intended purpose so the review has a basis for deciding.

## Remediation

Manual steps: IBM Block Storage Volume - Manual remediation steps: The encryption type of a Block Storage volume is fixed when the volume is created and cannot be changed. A volume or snapshot created from a provider-managed volume is also provider-managed, so a snapshot cannot be used to re-encrypt the data. If the reported volume is no longer required, delete it: https://cloud.ibm.com/docs/vpc?topic=vpc-managing-block-storage&interface=ui#delete If the data must be retained, log in to the IBM Cloud Console, navigate to 'VPC Infrastructure' > 'Block storage volumes' and click 'Create'. Do not import from a snapshot, and under 'Encryption' select 'Key Protect' or 'Hyper Protect Crypto Services' together with the customer managed root key to use. Attach the reported volume and the new volume to a virtual server instance, copy the data at the file system level, then detach both volumes. Delete the reported volume and any snapshots taken from it. For more information on customer managed encryption, see: https://cloud.ibm.com/docs/vpc?topic=vpc-vpc-encryption-about
