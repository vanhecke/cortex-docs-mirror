# Kerberos User Enumeration

ID: analytics/kerberos-user-enumeration
Severity: Medium
Type: analytics
MITRE: Account Discovery (T1087)
Tactics: Discovery (TA0007)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent
Modules: Identity Analytics

A high amount of Kerberos principal unknown errors were generated on users in the last hour. This may be indicative of Kerberos user enumeration.

## Goal

The attacker may attempt to gain an initial foothold in the domain by enumerating users and finding service accounts.

## Response

Check whether any service principal names (SPNs) were not set correctly, as they will always return a principal unknown error.
