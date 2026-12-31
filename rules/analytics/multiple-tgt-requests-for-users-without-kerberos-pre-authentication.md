# Multiple TGT requests for users without Kerberos pre-authentication
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Steal or Forge Kerberos Tickets: AS-REP Roasting (T1558.004)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-tgt-requests-for-users-without-kerberos-pre-authentication

## Description

Multiple TGT requests for users that do not require Kerberos pre-authentication were observed. This is typically a sign of an AS-REP attack.

## Attacker's goals

Crack account credentials by obtaining an easy-to-crack Kerberos ticket.

## Investigative actions

Check who used the host at the time of the alert, to rule out a benign service or tool requesting weak Kerberos encryption.

## Variations (fields that differ from the rule above)

### An excessive number of TGT requests were sent for users that do not require Kerberos pre-authentication
Sev: Low

### A TGT request was sent for a user who does not require Kerberos pre-authentication

**Description:**
A TGT request was sent for a user who does not require Kerberos pre-authentication. This might indicate an AS-REP attack.
