# Multiple TGT requests for users without Kerberos pre-authentication

ID: analytics/multiple-tgt-requests-for-users-without-kerberos-pre-authentication
Severity: Informational
Type: analytics
MITRE: Steal or Forge Kerberos Tickets: AS-REP Roasting (T1558.004)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

Multiple TGT requests for users that do not require Kerberos pre-authentication were observed. This is typically a sign of an AS-REP attack.

## Goal

Crack account credentials by obtaining an easy-to-crack Kerberos ticket.

## Response

Check who used the host at the time of the alert, to rule out a benign service or tool requesting weak Kerberos encryption.

## Variation 1: An excessive number of TGT requests were sent for users that do not require Kerberos pre-authentication

Name: An excessive number of TGT requests were sent for users that do not require Kerberos pre-authentication
Severity: Low

## Variation 2: A TGT request was sent for a user who does not require Kerberos pre-authentication

Name: A TGT request was sent for a user who does not require Kerberos pre-authentication
Description: A TGT request was sent for a user who does not require Kerberos pre-authentication. This might indicate an AS-REP attack.
