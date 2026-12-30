# Computer account with unconstrained delegation

ID: posture/detection-rules-computer-account-with-unconstrained-delegation
Severity: High
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies computer accounts configured for unconstrained Kerberos delegation. Accounts with unconstrained delegation can be more easily targeted for Kerberos-based attacks as they can impersonate any account.

## Response

Reconfigure the computer account to use constrained delegation or resource-based constrained delegation instead of unconstrained delegation. In Active Directory Users and Computers, open the computer properties, go to the Delegation tab, and select 'Trust this computer for delegation to specified services only'.
