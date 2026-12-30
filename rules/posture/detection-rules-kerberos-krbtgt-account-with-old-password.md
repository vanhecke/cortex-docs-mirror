# Kerberos krbtgt account with old password

ID: posture/detection-rules-kerberos-krbtgt-account-with-old-password
Severity: High
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies a Kerberos KRBTGT account whose password hasn't changed in over 180 days. An unchanged KRBTGT key increases the blast radius of a forged Golden Ticket attack.

## Response

Reset the KRBTGT account password. Note that the KRBTGT password must be reset twice (with a waiting period between resets equal to the maximum ticket lifetime) to fully invalidate all existing tickets. Plan this operation carefully as it will invalidate all existing Kerberos tickets in the domain.
