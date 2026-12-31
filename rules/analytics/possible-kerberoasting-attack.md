# Possible Kerberoasting attack
Sev: Medium
Tactic: Credential Access (TA0006)
Tech: Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)
ReqData: XDR Agent; XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-kerberoasting-attack

## Description

A user enumerated all service principals in the organization and specifically requested weak and deprecated encryption in a ticket request. This is typically a sign of a Kerberoasting attack.

## Attacker's goals

Crack account credentials by obtaining an easy-to-crack Kerberos ticket.

## Investigative actions

Check who used the host at the time of the alert to rule out a benign service or tool requesting weak Kerberos encryption.

## Variations (fields that differ from the rule above)

### Kerberoasting attack
Sev: High
