# Rare LDAP enumeration
Sev: Low
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087)
ReqData: Palo Alto Networks Firewall EAL Logs
Tags: LDAP Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-ldap-enumeration

## Description

Possible LDAP enumeration with a rare combination of queries.

## Attacker's goals

An adversary may utilize the LDAP protocol to gain information on the Active Directory environment and plan its lateral movement over the network.

## Investigative actions

Where possible, check the legitimacy of the process that executed these LDAP queries. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic, those search queries (often using wildcards) tend to be more suspicious.
