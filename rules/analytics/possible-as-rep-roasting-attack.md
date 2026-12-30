# Possible AS-REP Roasting Attack

ID: analytics/possible-as-rep-roasting-attack
Severity: Medium
Type: analytics
MITRE: Steal or Forge Kerberos Tickets: AS-REP Roasting (T1558.004)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent, XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user enumerated all accounts that don't require pre-authentication in the organization and specifically requested tickets for those accounts. This is typically a sign of an AS-REP Roasting attack.

## Goal

Crack account credentials by obtaining an easy-to-crack Kerberos ticket.

## Response

Check who used the host at the time of the alert, to rule out a benign service or tool requesting weak Kerberos encryption.

## Variation 1: AS-REP Roasting Attack

Name: AS-REP Roasting Attack
Severity: High
