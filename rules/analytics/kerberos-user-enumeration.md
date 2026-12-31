# Kerberos User Enumeration
Sev: Medium
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/kerberos-user-enumeration

## Description

A high amount of Kerberos principal unknown errors were generated on users in the last hour. This may be indicative of Kerberos user enumeration.

## Attacker's goals

The attacker may attempt to gain an initial foothold in the domain by enumerating users and finding service accounts.

## Investigative actions

Check whether any service principal names (SPNs) were not set correctly, as they will always return a principal unknown error.
