# Possible LDAP Enumeration Tool Usage
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087); Permission Groups Discovery: Domain Groups (T1069.002); Domain Trust Discovery (T1482); Remote System Discovery (T1018); System Network Configuration Discovery (T1016)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: LDAP Analytics (Client), LDAP Analytics (Server)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-ldap-enumeration-tool-usage

## Description

A user sent a suspicious enumeration query via LDAP. The query is associated with an LDAP enumeration tool that may be used during attacks against the organization.

## Attacker's goals

An attacker is attempting to enumerate Active Directory.

## Investigative actions

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Wide search queries (often using wildcards) tend to be more suspicious. In our case, we are looking for targeted search queries.

## Variations (fields that differ from the rule above)

### Possible admin enumeration via LDAP

### A user executed an LDAP enumeration query with suspicious characteristics
Sev: Medium

### Rare LDAP enumeration query executed by a user
Sev: Low
