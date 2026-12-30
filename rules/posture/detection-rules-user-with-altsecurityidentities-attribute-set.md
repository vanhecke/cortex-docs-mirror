# User with altSecurityIdentities attribute set

ID: posture/detection-rules-user-with-altsecurityidentities-attribute-set
Severity: Medium
Type: Detection
MITRE: T1550 (T1550) (T1550), T1098 (T1098) (T1098)
Tactics: TA0003 (TA0003) (TA0003), TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies user accounts with the altSecurityIdentities attribute configured. The altSecurityIdentities attribute maps X.509 certificates or external Kerberos accounts to an AD identity. When set on a privileged account, it can serve as a persistence mechanism or enable impersonation attacks.

## Response

Review the altSecurityIdentities attribute on this account. If the mapped certificates or external Kerberos identities are not required, remove them. In Active Directory Users and Computers, open the account properties, go to the Attribute Editor tab, and clear the altSecurityIdentities attribute. If the mapping is legitimate, ensure it uses strong certificate mapping (not weak mapping) as weak certificate mappings are vulnerable and unsupported since February 2025 (KB5014754).
