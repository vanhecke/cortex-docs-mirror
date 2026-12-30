# Suspicious LDAP search query executed

ID: analytics/suspicious-ldap-search-query-executed
Severity: Low
Type: analytics_bioc
MITRE: Account Discovery (T1087)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LDAP Analytics (Client)

A suspicious and unpopular LDAP search query was executed. This may be indicative of Active Directory domain enumeration, which may be used during attacks against the organization.

## Goal

An attacker is attempting to enumerate Active Directory.

## Response

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Wide search queries (often using wildcards) tend to be more suspicious. In our case, we are looking for targeted search queries.

## Variation 1: Suspicious LDAP search query executed

Severity: High

## Variation 2: Suspicious LDAP search query executed

MITRE: Domain Trust Discovery (T1482)

## Variation 3: Suspicious LDAP search query executed by an AI agent

Name: Suspicious LDAP search query executed by an AI agent
