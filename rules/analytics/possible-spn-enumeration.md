# Possible SPN enumeration

ID: analytics/possible-spn-enumeration
Severity: Informational
Type: analytics_bioc
MITRE: Account Discovery (T1087)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: LDAP Analytics (Client), LDAP Analytics (Server)

A possible SPN enumeration via LDAP was performed. Such enumeration may be used during attacks against the organization.

## Goal

An attacker is attempting to enumerate Active Directory.

## Response

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Wide search queries (often using wildcards) tend to be more suspicious. In our case, we are looking for targeted search queries.

## Variation 1: Suspicious SPN enumeration via LDAP

Name: Suspicious SPN enumeration via LDAP
Severity: Low
