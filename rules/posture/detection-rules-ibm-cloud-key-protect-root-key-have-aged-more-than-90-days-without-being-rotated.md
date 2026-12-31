# IBM Cloud Key Protect root key have aged more than 90 days without being rotated
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_KEY_PROTECT_KEY
Clouds: IBM_CLOUD
FID: 60000786
FType: IBM Cloud Key Protect root key have aged more than 90 days without being rotated
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-key-protect-root-key-have-aged-more-than-90-days-without-being-rotated

## Description

IBM Cloud Key Protect is a centralised key management service that stores and manages the root keys used to encrypt data across IBM Cloud services. Key rotation replaces the cryptographic material behind a root key on a scheduled basis so that any single key version protects only a bounded window of data. This policy identifies active, non-extractable root keys that have not been rotated for more than 90 days. A key qualifies either when it has never been rotated and was created more than 90 days ago, or when its most recent rotation is older than 90 days. When a root key is left unrotated, the volume of data protected by a single cryptographic version grows without limit. An attacker who recovers that key material, or an insider who retains access after their role changes, can decrypt everything the key has ever wrapped rather than a limited slice. Long-lived keys also defeat the containment that rotation is meant to provide, because revoking a compromised version becomes an operation that affects all historical data at once. As a remediation, enable an automatic rotation policy on the root key with an interval of 90 days or less, or perform a manual rotation and then schedule recurring rotations. After rotating, confirm that dependent services have picked up the new key version and that the rotation policy reports an interval within your organisation's cryptographic standard.

## Remediation

Manual steps: IBM Key Protect Key - Manual remediation steps: Log in to the IBM Cloud console. Click on Menu Icon and navigate to 'Resource list', From the list of resources, select your provisioned instance of Key Protect in which the reported root key resides. Select the key and click on three dots on the right corner of the row to open the list of options for the key that you want to rotate. Click on 'Rotate'. In the 'Rotation' window, click on 'Rotate Key' To set the rotation policy, under 'Manage rotation policy', enable 'Rotation policy' checkbox and select the day intervals for the key rotation as per the requirement. Click on 'Set policy' button to establish this policy.
