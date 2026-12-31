# Possible AS-REP Roasting Attack
Sev: Medium
Tactic: Credential Access (TA0006)
Tech: Steal or Forge Kerberos Tickets: AS-REP Roasting (T1558.004)
ReqData: XDR Agent; XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-as-rep-roasting-attack

## Description

A user enumerated all accounts that don't require pre-authentication in the organization and specifically requested tickets for those accounts. This is typically a sign of an AS-REP Roasting attack.

## Attacker's goals

Crack account credentials by obtaining an easy-to-crack Kerberos ticket.

## Investigative actions

Check who used the host at the time of the alert, to rule out a benign service or tool requesting weak Kerberos encryption.

## Variations (fields that differ from the rule above)

### AS-REP Roasting Attack
Sev: High
