# Possible LDAP Enumeration of Microsoft Configuration Manager
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: LDAP Analytics (Client), LDAP Analytics (Server), Microsoft SCCM Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-ldap-enumeration-of-microsoft-configuration-manager

## Description

A possible enumeration on Microsoft Configuration Manager via LDAP was performed. Such enumeration may be used during attacks against the organization.

## Attacker's goals

An attacker is attempting to enumerate Microsoft Configuration Manager.

## Investigative actions

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Wide search queries (often using wildcards) tend to be more suspicious. In our case, we are looking for targeted search queries. Looking for suspicious activity or logins to the Microsoft Configuration Manager site server.

## Variations (fields that differ from the rule above)

### Suspicious enumeration on Microsoft Configuration Manager via LDAP
Sev: Low
