# Multiple Weakly-Encrypted Kerberos Tickets Received

ID: analytics/multiple-weakly-encrypted-kerberos-tickets-received
Severity: Low
Type: analytics
MITRE: Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)
Tactics: Credential Access (TA0006)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent

A user accessed a number of services associated with user accounts in the 10 minutes leading to the alert, generating a number of weakly encrypted Kerberos TGS (ticket granting service) tickets that is significantly larger than the number of weakly encrypted TGS tickets received by that user in the 30 days leading to the alert. Services associated with user accounts are a common target for Kerberoasting due to default weak encryption.

## Goal

Crack account credentials by obtaining easy-to-crack Kerberos tickets.

## Response

Check who used the host at the time of the alert, to rule out a benign service or tool accessing those services.
