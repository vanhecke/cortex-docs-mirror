# IBM Cloud Block Storage Snapshot for VPC is not encrypted with customer managed keys
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_BLOCK_STORAGE_SNAPSHOT
Clouds: IBM_CLOUD
FID: 60000788
FType: IBM Cloud Block Storage Snapshot for VPC is not encrypted with customer managed keys
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-block-storage-snapshot-for-vpc-is-not-encrypted-with-customer-managed-keys

## Description

Block Storage snapshots for VPC encrypted with provider-managed keys rather than customer-managed keys leave the organisation without independent control over the key protecting point-in-time copies of volume data. Snapshots retain a full copy of the source volume contents, including any sensitive data present at capture time. When encryption is provider-managed, key material is generated and rotated entirely by the platform, and the account holder cannot revoke access, enforce a rotation schedule or apply a dual-authorisation deletion control. An attacker who obtains sufficient platform permissions can restore a snapshot into a volume they control, reading its contents without ever touching the original volume or triggering controls applied to it. The practical impact is a loss of cryptographic containment: data cannot be rendered inaccessible by destroying a key, and key usage is not independently auditable. Snapshots frequently outlive the volumes they came from and are often overlooked in data-retention reviews, so unencrypted-by-customer-key copies accumulate silently and extend the window of exposure well beyond the life of the original workload. Create snapshots from volumes encrypted with a customer-managed key held in a key management service, so the snapshot inherits that protection. Restrict who may restore snapshots, enable rotation and deletion safeguards on the key, and review existing snapshots for ones still using provider-managed encryption.

## Remediation

Manual steps: IBM Block Storage Snapshot - Manual remediation steps: A snapshot always inherits the encryption of its source volume and cannot be changed after creation. A volume restored from the reported snapshot is also provider-managed, so the snapshot cannot be remediated in place. Identify the source volume of the reported snapshot. If the source volume is provider-managed, first migrate its data to a new volume encrypted with a customer managed key ('Key Protect' or 'Hyper Protect Crypto Services'), as described in the remediation for the IBM Cloud data disk and OS disk rules. Create new snapshots from the customer managed key encrypted volume: https://cloud.ibm.com/docs/vpc?topic=vpc-snapshots-vpc-create&interface=ui#snapshots-vpc-create-from-vol-details Once the new snapshots are available, delete the reported snapshot and update any backup policy that created it so that it targets the new volume. For more information on snapshot encryption, see: https://cloud.ibm.com/docs/vpc?topic=vpc-snapshots-vpc-about
