# A user sent multiple TGT requests to irregular service

ID: analytics/a-user-sent-multiple-tgt-requests-to-irregular-service
Severity: Low
Type: analytics
MITRE: Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user sent multiple TGT requests to services other than KRBTGT and KADMIN. This is typically a sign of a Kerberoasting attack.

## Goal

Crack account credentials by obtaining an easy-to-crack Kerberos ticket.

## Response

Check who used the host at the time of the alert, to rule out a benign service or tool requesting weak Kerberos encryption.

## Variation 1: A user sent an excessive number of TGT requests to irregular services

Name: A user sent an excessive number of TGT requests to irregular services
Severity: Medium

## Variation 2: A user sent a TGT request to irregular service

Name: A user sent a TGT request to irregular service
Severity: Informational
Description: A user sent a TGT request to a service other than KRBTGT and KADMIN. This might indicate an attempt to perform a Kerberoasting attack.
