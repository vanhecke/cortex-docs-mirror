# Suspicious LDAP search query executed
Sev: Low
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LDAP Analytics (Client)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-ldap-search-query-executed

## Description

A suspicious and unpopular LDAP search query was executed. This may be indicative of Active Directory domain enumeration, which may be used during attacks against the organization.

## Attacker's goals

An attacker is attempting to enumerate Active Directory.

## Investigative actions

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Wide search queries (often using wildcards) tend to be more suspicious. In our case, we are looking for targeted search queries.

## Variations (fields that differ from the rule above)

### Suspicious LDAP search query executed
Sev: High

### Suspicious LDAP search query executed
Tech: Domain Trust Discovery (T1482)

### Suspicious LDAP search query executed by an AI agent
