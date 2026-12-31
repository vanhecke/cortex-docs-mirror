# A user executed multiple LDAP enumeration queries
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087); Permission Groups Discovery: Domain Groups (T1069.002); Domain Trust Discovery (T1482); Remote System Discovery (T1018); System Network Configuration Discovery (T1016)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: LDAP Analytics (Server)
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-executed-multiple-ldap-enumeration-queries

## Description

A user executed multiple LDAP enumeration queries.

## Attacker's goals

An adversary may utilize the LDAP protocol to gain information on the Active Directory environment and plan its lateral movement over the network.

## Investigative actions

Where possible, check the legitimacy of the process that executed these LDAP queries. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic, those search queries (often using wildcards) tend to be more suspicious.

## Variations (fields that differ from the rule above)

### A user executed suspicious LDAP enumeration queries
Sev: Low
