# A user received multiple weakly encrypted service tickets

ID: analytics/a-user-received-multiple-weakly-encrypted-service-tickets
Severity: Informational
Type: analytics
MITRE: Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user received multiple weakly encrypted service tickets. This is typically a sign of a Kerberoasting attack.

## Goal

Crack account credentials by obtaining an easy-to-crack Kerberos ticket.

## Response

Check who used the host at the time of the alert, to rule out a benign service or tool requesting weak Kerberos encryption.

## Variation 1: Abnormal issuance of weakly encrypted service tickets to a user

Name: Abnormal issuance of weakly encrypted service tickets to a user
Severity: Low
