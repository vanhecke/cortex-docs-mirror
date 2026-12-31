# LDAP AD CS Enumeration via Attack Tool
Sev: Low
Tactic: Discovery (TA0007); Credential Access (TA0006)
Tech: Account Discovery (T1087); Steal or Forge Authentication Certificates (T1649)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: LDAP Analytics (Client), LDAP Analytics (Server), Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ldap-ad-cs-enumeration-via-attack-tool

## Description

A user sent a suspicious AD CS enumeration query via LDAP. The query is associated with an AD CS LDAP enumeration tool that may be used during attacks against the organization.

## Attacker's goals

An attacker is attempting to enumerate Active Directory.

## Investigative actions

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Wide search queries (often using wildcards) tend to be more suspicious. In our case, we are looking for targeted search queries.

## Variations (fields that differ from the rule above)

### Abnormal LDAP AD CS Enumeration via Attack Tool
Sev: Medium
