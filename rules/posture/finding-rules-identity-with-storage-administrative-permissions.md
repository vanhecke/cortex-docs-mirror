# Identity with Storage Administrative Permissions
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: CIEM
Assets: GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: GCP
FID: 40005540
FType: Identity with storage administrative permissions found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-storage-administrative-permissions

## Description

The identity holds administrative-level permissions over cloud storage, including the ability to modify stored objects and change storage configuration. Such broad control over storage makes the identity a high-value target: if compromised, an attacker could tamper with, exfiltrate, or destroy data at rest. Storage administrative permissions should be limited to identities that strictly require them.
