# Possible Kerberos User Enumeration

ID: analytics/possible-kerberos-user-enumeration
Severity: Informational
Type: analytics
MITRE: Account Discovery: Domain Account (T1087.002)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

Multiple Kerberos TGT requests with KDC_ERR_C_PRINCIPAL_UNKNOWN errors were generated on different users in the last 10 minutes which may indicate Kerberos user enumeration.

## Goal

The attacker may attempt to gain an initial foothold in the domain by enumerating users.

## Response

Identify the source host from which the failed logons originated, by making sure the IP is not a shared address. Check the host from which the errors originated, and verify the legitimacy of the TGT requests. Correlate successful logons from the source host to identify potential account compromises following the failed attempts. Review source host activity to detect any additional suspicious or lateral movement behavior.

## Variation 1: Possible Kerberos User Enumeration Involving Exposed Users

Name: Possible Kerberos User Enumeration Involving Exposed Users
Severity: Low
