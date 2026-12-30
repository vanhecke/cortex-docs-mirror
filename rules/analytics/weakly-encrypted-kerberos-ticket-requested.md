# Weakly-Encrypted Kerberos Ticket Requested

ID: analytics/weakly-encrypted-kerberos-ticket-requested
Severity: Low
Type: analytics_bioc
MITRE: Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)
Tactics: Credential Access (TA0006)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent

A user specifically requested weak and deprecated encryption in a Kerberos TGS request. This provides easy-to-crack hashes and is typically a sign of a Kerberoasting attack.

## Goal

Crack account credentials by obtaining an easy-to-crack Kerberos ticket.

## Response

Check who used the host at the time of the alert to rule out a benign service or tool requesting weak Kerberos encryption.

## Variation 1: Weakly-Encrypted Kerberos Ticket Requested on a sensitive server

Name: Weakly-Encrypted Kerberos Ticket Requested on a sensitive server
Severity: Medium
Description: A user specifically requested weak and deprecated encryption in a Kerberos TGS request. This provides easy-to-crack hashes and is typically a sign of a Kerberoasting attack. This action occurred on a sensitive server, which may indicate a malicious activity.
