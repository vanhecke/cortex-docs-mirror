# LDAP search query from an unpopular and unsigned process

ID: analytics/ldap-search-query-from-an-unpopular-and-unsigned-process
Severity: Low
Type: analytics_bioc
MITRE: Account Discovery (T1087)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LDAP Analytics (Client)

An unpopular and unsigned process performed an LDAP search query. This may be indicative of LDAP enumeration.

## Goal

An attacker is attempting to enumerate Active Directory.

## Response

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Generic search queries (often using wildcards) tend to be more suspicious.
