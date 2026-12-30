# Account with Constrained Delegation configured to krbtgt

ID: posture/detection-rules-account-with-constrained-delegation-configured-to-krbtgt
Severity: Critical
Type: Detection
MITRE: T1558 (T1558) (T1558)
Tactics: TA0006 (TA0006) (TA0006), TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies accounts that have constrained delegation configured to the krbtgt service. Creating a Kerberos delegation to the krbtgt account allows that principal (user or computer) to generate a TGS request to the krbtgt account as any user, which has the effect of generating a TGT similar to a Golden Ticket.

## Response

Remove the krbtgt service from the account's msDS-AllowedToDelegateTo attribute immediately. In Active Directory Users and Computers, open the account properties, go to the Delegation tab, and remove any entries referencing the krbtgt service. There is no legitimate reason for an account to have constrained delegation to krbtgt. Investigate whether this configuration was set maliciously as it could indicate a persistence mechanism.
