# A user executed multiple LDAP enumeration queries

ID: analytics/a-user-executed-multiple-ldap-enumeration-queries
Severity: Informational
Type: analytics
MITRE: Account Discovery (T1087), Permission Groups Discovery: Domain Groups (T1069.002), Domain Trust Discovery (T1482), Remote System Discovery (T1018), System Network Configuration Discovery (T1016)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: LDAP Analytics (Server)

A user executed multiple LDAP enumeration queries.

## Goal

An adversary may utilize the LDAP protocol to gain information on the Active Directory environment and plan its lateral movement over the network.

## Response

Where possible, check the legitimacy of the process that executed these LDAP queries. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic, those search queries (often using wildcards) tend to be more suspicious.

## Variation 1: A user executed suspicious LDAP enumeration queries

Name: A user executed suspicious LDAP enumeration queries
Severity: Low
