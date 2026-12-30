# IBM Cloud Key Protect Key dual authorization for deletion is not enabled

ID: posture/detection-rules-ibm-cloud-key-protect-key-dual-authorization-for-deletion-is-not-enabled
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Key Protect keys without dual authorization for deletion can be destroyed by a single identity, and destroying a key renders every resource encrypted under it permanently unreadable. Dual authorization requires one identity to set a key for deletion and a second, distinct identity to confirm it, interposing a deliberate human check before an irreversible operation. Without it, a single compromised credential, a mistaken command or a malicious insider removes the key in one step. Because the key protects data at rest across potentially many volumes, buckets and service instances, the loss cascades well beyond the key itself, and no restore path exists once the key material is gone. Destructive attackers increasingly target key material precisely because it converts a containment problem into an unrecoverable one. The impact is permanent data loss rather than data exposure, affecting every resource bound to the key simultaneously. Backups encrypted under the same key are destroyed along with the primary copies, so conventional recovery procedures do not help. Enable dual authorization for deletion on keys protecting production data so that scheduling and confirming a deletion require separate identities. Restrict the permission to delete keys, review which resources are bound to each key before any deletion, and alert whenever a key is scheduled for deletion.

## Response

Manual steps: IBM Key Protect Key - Manual remediation steps: Login to IBM Cloud CLI For setting up the IBM cloud CLI for Key Protect, please refer to the below URL: https://cloud.ibm.com/docs/key-protect?topic=key-protect-set-up-cli#install-cli To change the region where the reported Key Protect instance is located, run the following IBM cloud CLI command: ibmcloud target -r <TARGET_INSTANCE_REGION> To enable dual authorization policy for your Key Protect instance key, run the following IBM cloud CLI command: ibmcloud kp key policy-update dual-auth-delete --enable --instance-id <TARGET_INSTANCE_ID where the reported key is present> Reference: https://cloud.ibm.com/docs/key-protect?topic=key-protect-key-protect-cli-reference#kp-key-policy-update-dual To enable dual authorization settings at the instance level, Please refer to the below URL. https://cloud.ibm.com/docs/key-protect?topic=key-protect-manage-dual-auth
