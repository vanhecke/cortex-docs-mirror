# A user sent multiple TGT requests to irregular service
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-sent-multiple-tgt-requests-to-irregular-service

## Description

A user sent multiple TGT requests to services other than KRBTGT and KADMIN. This is typically a sign of a Kerberoasting attack.

## Attacker's goals

Crack account credentials by obtaining an easy-to-crack Kerberos ticket.

## Investigative actions

Check who used the host at the time of the alert, to rule out a benign service or tool requesting weak Kerberos encryption.

## Variations (fields that differ from the rule above)

### A user sent an excessive number of TGT requests to irregular services
Sev: Medium

### A user sent a TGT request to irregular service
Sev: Informational

**Description:**
A user sent a TGT request to a service other than KRBTGT and KADMIN. This might indicate an attempt to perform a Kerberoasting attack.
