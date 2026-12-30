# Account with Kerberos protocol transition delegation configured

ID: posture/detection-rules-account-with-kerberos-protocol-transition-delegation-configured
Severity: Medium
Type: Detection
MITRE: T1187 (T1187) (T1187)
Tactics: TA0006 (TA0006) (TA0006), TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies accounts that have constrained delegation with protocol transition (TRUSTED_TO_AUTH_FOR_DELEGATION) enabled. Protocol transition allows the delegated service to use any available authentication protocol, including weaker ones like NTLM. Compromised services with this configuration can reduce the quality of their authentication protocol, making it more easily compromised.

## Response

Review whether protocol transition is required for this account. If not needed, remove the TRUSTED_TO_AUTH_FOR_DELEGATION flag from the account's UserAccountControl attribute. In Active Directory Users and Computers, open the account properties, go to the Delegation tab, and change from 'Use any authentication protocol' to 'Use Kerberos only'. This ensures that only Kerberos authentication is used for delegation, preventing downgrade attacks.
