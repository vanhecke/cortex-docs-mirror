# Possible LDAP enumeration by unsigned process

ID: analytics/possible-ldap-enumeration-by-unsigned-process
Severity: Informational
Type: analytics
MITRE: Account Discovery (T1087)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LDAP Analytics (Client)

An unsigned process performed multiple different LDAP search queries. This may be indicative of LDAP enumeration.

## Goal

An attacker is attempting to enumerate Active Directory.

## Response

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Generic search queries (often using wildcards) tend to be more suspicious.

## Variation 1: Possible LDAP enumeration by unsigned process

Severity: Medium

## Variation 2: Possible LDAP enumeration by unsigned process

Severity: Low
