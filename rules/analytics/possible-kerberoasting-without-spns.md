# Possible Kerberoasting without SPNs

ID: analytics/possible-kerberoasting-without-spns
Severity: Low
Type: analytics_bioc
MITRE: Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)
Tactics: Credential Access (TA0006)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent

A user specifically requested weak and deprecated encryption in a Kerberos TGS request. This provides easy-to-crack hashes, and is typically a sign of a Kerberoasting attack. The requested service was specified by using a suspicious SPN type, which is often used by Kerberoasting tools to request by SAN instead of SPN.

## Goal

Crack service account credentials by obtaining an easy-to-crack Kerberos ticket.

## Response

Check who used the host at the time of the alert to rule out a benign service or tool requesting weak Kerberos encryption.

## Variation 1: Possible Kerberoasting without SPNs on a sensitive server

Name: Possible Kerberoasting without SPNs on a sensitive server
Severity: Medium
