# IBM Cloud Block Storage volume for VPC is not encrypted with BYOK
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_BLOCK_STORAGE_VOLUME; IBM_KEY_PROTECT_REGISTRATION
Clouds: IBM_CLOUD
FID: 60000851
FType: IBM Cloud Block Storage volume for VPC is not encrypted with BYOK
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-block-storage-volume-for-vpc-is-not-encrypted-with-byok

## Description

Block Storage volumes for VPC without a key management registration are not protected by a customer-managed key, leaving the organisation unable to control or revoke the key that protects volume data at rest. A volume encrypted with a customer-managed key has a corresponding registration recorded by the key management service, associating the key with the resource that consumes it. Where no registration exists, the volume relies on provider-managed encryption, so key rotation, access revocation and deletion safeguards are outside the account holder's control. An attacker able to attach the volume to an instance they control, or to restore it elsewhere, reads its contents without needing any key material, because decryption is transparent to anyone holding the platform permission to mount it. Without customer-managed keys the organisation cannot cryptographically erase data by destroying a key, cannot demonstrate independent key custody to an auditor, and cannot detect anomalous key usage. Volumes often carry database files, application state and credentials, so the exposure extends to any secret written to disk. Provision volumes with a customer-managed key from a key management service and confirm the registration appears against the volume. Apply rotation and dual-authorisation deletion to the key, restrict permission to attach or restore volumes, and review existing volumes that have no registration.

## Remediation

Manual steps: IBM Block Storage Volume, IBM Key Protect Registration - Manual remediation steps: A storage volume can be encrypted with BYOK only at the time of creation. Please Create a snapshot using the below URL: https://cloud.ibm.com/docs/vpc?topic=vpc-snapshots-vpc-create&interface=ui#snapshots-vpc-create-from-vol-details Please create a storage volume from the above-created snapshot with BYOK, refer to below URL: https://cloud.ibm.com/docs/vpc?topic=vpc-snapshots-vpc-restore&interface=ui#snapshots-vpc-restore-snaphot-list-ui Under the 'Encryption at rest' section, select 'Key Protect'. Under 'Encryption service instance' and 'Key name', select the instance and key to be used for encryption. Click 'Create block storage volume' button. The side panel closes, and a message indicate the restored volume. Please delete the reported block storage volume using the below URL: https://cloud.ibm.com/docs/vpc?topic=vpc-managing-block-storage&interface=ui#delete
