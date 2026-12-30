# Discovery of accounts with pre-authentication disabled via LDAP

ID: analytics/discovery-of-accounts-with-pre-authentication-disabled-via-ldap
Severity: Low
Type: analytics_bioc
MITRE: Account Discovery (T1087), Steal or Forge Kerberos Tickets: AS-REP Roasting (T1558.004)
Tactics: Discovery (TA0007), Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: LDAP Analytics (Server), LDAP Analytics (Client)

A possible discovery of accounts without pre-authentication required via LDAP was performed. Such enumeration may be used during attacks against the organization.

## Goal

An attacker is attempting to enumerate Active Directory.

## Response

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Correlate logs from the same host or user for related LDAP queries or other unusual activities. Audit accounts flagged as not requiring pre-authentication and verify compliance with security policies. Determine whether the search query is generic. Wide search queries (often using wildcards) tend to be more suspicious. In our case, we are looking for targeted search queries.

## Variation 1: Suspicious discovery of accounts without pre-authentication required via LDAP

Name: Suspicious discovery of accounts without pre-authentication required via LDAP
Severity: Medium
