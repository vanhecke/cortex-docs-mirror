# Possible GPO Enumeration

ID: analytics/possible-gpo-enumeration
Severity: Informational
Type: analytics_bioc
MITRE: Group Policy Discovery (T1615)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: LDAP Analytics (Client), LDAP Analytics (Server)

A possible GPO enumeration via LDAP was performed. Such enumeration may be used during attacks against the organization.

## Goal

An attacker is attempting to enumerate Active Directory.

## Response

Investigate the LDAP search query for any suspicious indicators. Look for additional LDAP queries the user executed that might be suspicious. Determine whether the search query is generic. Wide search queries (often using wildcards) tend to be more suspicious. In our case, we are looking for targeted search queries. Check if the process executes LDAP search queries as part of its normal behavior.

## Variation 1: Suspicious GPO Enumeration by an LDAP tool

Name: Suspicious GPO Enumeration by an LDAP tool
Severity: Medium

## Variation 2: Possible GPO Enumeration by a Suspicious Process

Name: Possible GPO Enumeration by a Suspicious Process
Severity: Low
