# User with the attribute userPassword set

ID: posture/detection-rules-user-with-the-attribute-userpassword-set
Severity: Medium
Type: Detection
MITRE: T1003 (T1003) (T1003)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Detects accounts that have the userPassword LDAP attribute set. The userPassword attribute stores passwords in clear text and can be queried using LDAP, which can potentially expose passwords.

## Response

Remove the userPassword attribute from the affected account. Use Active Directory Users and Computers or PowerShell to clear the userPassword attribute: Set-ADUser -Identity -Clear userPassword Ensure that no applications or services rely on this attribute before removing it.
