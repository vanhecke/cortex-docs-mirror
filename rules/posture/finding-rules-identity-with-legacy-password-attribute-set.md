# Identity with legacy password attribute set

ID: posture/finding-rules-identity-with-legacy-password-attribute-set
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Detects accounts that have the userPassword LDAP attribute set. The userPassword attribute stores passwords in clear text and can be queried using LDAP, which can potentially expose passwords.
