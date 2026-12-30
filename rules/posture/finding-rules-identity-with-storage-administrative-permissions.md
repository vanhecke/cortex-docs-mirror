# Identity with Storage Administrative Permissions

ID: posture/finding-rules-identity-with-storage-administrative-permissions
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The identity holds administrative-level permissions over cloud storage, including the ability to modify stored objects and change storage configuration. Such broad control over storage makes the identity a high-value target: if compromised, an attacker could tamper with, exfiltrate, or destroy data at rest. Storage administrative permissions should be limited to identities that strictly require them.
