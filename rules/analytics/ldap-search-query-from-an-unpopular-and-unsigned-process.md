# LDAP search query from an unpopular and unsigned process
Sev: Low
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LDAP Analytics (Client)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ldap-search-query-from-an-unpopular-and-unsigned-process

## Description

An unpopular and unsigned process performed an LDAP search query. This may be indicative of LDAP enumeration.

## Attacker's goals

An attacker is attempting to enumerate Active Directory.

## Investigative actions

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Generic search queries (often using wildcards) tend to be more suspicious.
