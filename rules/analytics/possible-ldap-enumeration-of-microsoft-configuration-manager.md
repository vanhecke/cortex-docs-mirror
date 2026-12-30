# Possible LDAP Enumeration of Microsoft Configuration Manager

ID: analytics/possible-ldap-enumeration-of-microsoft-configuration-manager
Severity: Informational
Type: analytics_bioc
MITRE: Account Discovery (T1087)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: LDAP Analytics (Client), LDAP Analytics (Server), Microsoft SCCM Analytics

A possible enumeration on Microsoft Configuration Manager via LDAP was performed. Such enumeration may be used during attacks against the organization.

## Goal

An attacker is attempting to enumerate Microsoft Configuration Manager.

## Response

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Wide search queries (often using wildcards) tend to be more suspicious. In our case, we are looking for targeted search queries. Looking for suspicious activity or logins to the Microsoft Configuration Manager site server.

## Variation 1: Suspicious enumeration on Microsoft Configuration Manager via LDAP

Name: Suspicious enumeration on Microsoft Configuration Manager via LDAP
Severity: Low
