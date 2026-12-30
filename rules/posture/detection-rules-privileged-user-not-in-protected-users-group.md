# Privileged user not in Protected Users group

ID: posture/detection-rules-privileged-user-not-in-protected-users-group
Severity: Medium
Type: Detection
Tactics: TA0006 (TA0006) (TA0006), TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies privileged user accounts that are not members of the Protected Users group. The Protected Users group provides additional protections against credential theft, including preventing NTLM authentication, Kerberos delegation, and caching of plaintext credentials. Privileged accounts not in this group are more vulnerable to credential-based attacks.

## Response

Add the privileged user account to the Protected Users group in Active Directory. Before adding, verify that the account does not rely on NTLM authentication, Kerberos delegation, or DES/RC4 encryption, as these are blocked for Protected Users group members. Test in a non-production environment first.
