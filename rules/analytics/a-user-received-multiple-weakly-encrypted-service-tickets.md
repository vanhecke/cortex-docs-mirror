# A user received multiple weakly encrypted service tickets
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-received-multiple-weakly-encrypted-service-tickets

## Description

A user received multiple weakly encrypted service tickets. This is typically a sign of a Kerberoasting attack.

## Attacker's goals

Crack account credentials by obtaining an easy-to-crack Kerberos ticket.

## Investigative actions

Check who used the host at the time of the alert, to rule out a benign service or tool requesting weak Kerberos encryption.

## Variations (fields that differ from the rule above)

### Abnormal issuance of weakly encrypted service tickets to a user
Sev: Low
