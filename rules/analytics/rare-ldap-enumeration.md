# Rare LDAP enumeration

ID: analytics/rare-ldap-enumeration
Severity: Low
Type: analytics
MITRE: Account Discovery (T1087)
Tactics: Discovery (TA0007)
Data sources: Palo Alto Networks Firewall EAL Logs
Tags: LDAP Analytics

Possible LDAP enumeration with a rare combination of queries.

## Goal

An adversary may utilize the LDAP protocol to gain information on the Active Directory environment and plan its lateral movement over the network.

## Response

Where possible, check the legitimacy of the process that executed these LDAP queries. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic, those search queries (often using wildcards) tend to be more suspicious.
