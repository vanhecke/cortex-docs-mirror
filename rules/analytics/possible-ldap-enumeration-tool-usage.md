# Possible LDAP Enumeration Tool Usage

ID: analytics/possible-ldap-enumeration-tool-usage
Severity: Informational
Type: analytics_bioc
MITRE: Account Discovery (T1087), Permission Groups Discovery: Domain Groups (T1069.002), Domain Trust Discovery (T1482), Remote System Discovery (T1018), System Network Configuration Discovery (T1016)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: LDAP Analytics (Client), LDAP Analytics (Server)

A user sent a suspicious enumeration query via LDAP. The query is associated with an LDAP enumeration tool that may be used during attacks against the organization.

## Goal

An attacker is attempting to enumerate Active Directory.

## Response

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Wide search queries (often using wildcards) tend to be more suspicious. In our case, we are looking for targeted search queries.

## Variation 1: Possible admin enumeration via LDAP

Name: Possible admin enumeration via LDAP

## Variation 2: A user executed an LDAP enumeration query with suspicious characteristics

Name: A user executed an LDAP enumeration query with suspicious characteristics
Severity: Medium

## Variation 3: Rare LDAP enumeration query executed by a user

Name: Rare LDAP enumeration query executed by a user
Severity: Low
