# Possible Kerberos User Enumeration
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Account Discovery: Domain Account (T1087.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-kerberos-user-enumeration

## Description

Multiple Kerberos TGT requests with KDC_ERR_C_PRINCIPAL_UNKNOWN errors were generated on different users in the last 10 minutes which may indicate Kerberos user enumeration.

## Attacker's goals

The attacker may attempt to gain an initial foothold in the domain by enumerating users.

## Investigative actions

Identify the source host from which the failed logons originated, by making sure the IP is not a shared address. Check the host from which the errors originated, and verify the legitimacy of the TGT requests. Correlate successful logons from the source host to identify potential account compromises following the failed attempts. Review source host activity to detect any additional suspicious or lateral movement behavior.

## Variations (fields that differ from the rule above)

### Possible Kerberos User Enumeration Involving Exposed Users
Sev: Low
