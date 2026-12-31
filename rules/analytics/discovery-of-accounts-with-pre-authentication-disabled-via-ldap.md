# Discovery of accounts with pre-authentication disabled via LDAP
Sev: Low
Tactic: Discovery (TA0007); Credential Access (TA0006)
Tech: Account Discovery (T1087); Steal or Forge Kerberos Tickets: AS-REP Roasting (T1558.004)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: LDAP Analytics (Server), LDAP Analytics (Client)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/discovery-of-accounts-with-pre-authentication-disabled-via-ldap

## Description

A possible discovery of accounts without pre-authentication required via LDAP was performed. Such enumeration may be used during attacks against the organization.

## Attacker's goals

An attacker is attempting to enumerate Active Directory.

## Investigative actions

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Correlate logs from the same host or user for related LDAP queries or other unusual activities. Audit accounts flagged as not requiring pre-authentication and verify compliance with security policies. Determine whether the search query is generic. Wide search queries (often using wildcards) tend to be more suspicious. In our case, we are looking for targeted search queries.

## Variations (fields that differ from the rule above)

### Suspicious discovery of accounts without pre-authentication required via LDAP
Sev: Medium
