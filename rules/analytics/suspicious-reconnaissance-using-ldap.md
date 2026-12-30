# Suspicious reconnaissance using LDAP

ID: analytics/suspicious-reconnaissance-using-ldap
Severity: Informational
Type: analytics
MITRE: Account Discovery (T1087)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LDAP Analytics (Client)

A process executed multiple suspicious LDAP search queries. This may be indicative of LDAP enumeration.

## Goal

An attacker is attempting to enumerate Active Directory.

## Response

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Generic search queries (often using wildcards) tend to be more suspicious.

## Variation 1: Suspicious reconnaissance using LDAP from untrusted process

Name: Suspicious reconnaissance using LDAP from untrusted process
Severity: Low
