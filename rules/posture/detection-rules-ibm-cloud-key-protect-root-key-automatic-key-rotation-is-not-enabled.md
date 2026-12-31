# IBM Cloud Key Protect root key automatic key rotation is not enabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_KEY_PROTECT_KEY
Clouds: IBM_CLOUD
FID: 60000790
FType: IBM Cloud Key Protect root key automatic key rotation is not enabled
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-key-protect-root-key-automatic-key-rotation-is-not-enabled

## Description

Key Protect root keys without an automatic rotation policy remain in use indefinitely, extending the period during which a single piece of key material protects data and any exposure of it stays exploitable. Root keys wrap the data encryption keys used by other services, so their compromise unwraps everything beneath them. Automatic rotation generates new key material on a schedule while retaining earlier versions for decryption, limiting how much data is protected by any one version and bounding the value of a single disclosure. Without rotation, the same material may protect years of accumulated data, and a copy obtained at any point in that period stays useful indefinitely. Key material leaks through operational channels more often than through cryptographic attack: backups, support bundles, misconfigured exports and departing administrators. The practical effect is an ever-growing blast radius for one key and an inability to demonstrate the key lifecycle management most regulatory frameworks expect. Rotation is also a prerequisite for responding to a suspected disclosure without re-encrypting every dependent resource by hand. Enable an automatic rotation policy on root keys with an interval matching the data's sensitivity, and verify that dependent services pick up new versions. Combine rotation with restricted key access and deletion safeguards, and alert when a rotation policy is removed or disabled.

## Remediation

Manual steps: IBM Key Protect Key - Manual remediation steps: Log in to the IBM Cloud console. Click on Menu Icon and navigate to 'Resource list', From the list of resources, under security section, select your provisioned instance of Key Protect, in which the reported root key resides. Select the key and click on the three dots on the right corner of the row to open the list of options for the key for which you want to set the rotation policy. Click on 'Rotate' To set the rotation policy, under the 'Manage rotation policy' section, enable the 'Rotation policy' checkbox and select the day intervals for the key rotation as per the requirement. Click on the 'Set policy' button to establish this policy.
