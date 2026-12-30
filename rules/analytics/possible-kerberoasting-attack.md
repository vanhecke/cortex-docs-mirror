# Possible Kerberoasting attack

ID: analytics/possible-kerberoasting-attack
Severity: Medium
Type: analytics
MITRE: Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent, XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Non-Human Identity Analytics

A user enumerated all service principals in the organization and specifically requested weak and deprecated encryption in a ticket request. This is typically a sign of a Kerberoasting attack.

## Goal

Crack account credentials by obtaining an easy-to-crack Kerberos ticket.

## Response

Check who used the host at the time of the alert to rule out a benign service or tool requesting weak Kerberos encryption.

## Variation 1: Kerberoasting attack

Name: Kerberoasting attack
Severity: High
