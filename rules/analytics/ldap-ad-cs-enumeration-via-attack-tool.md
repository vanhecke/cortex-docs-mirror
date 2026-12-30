# LDAP AD CS Enumeration via Attack Tool

ID: analytics/ldap-ad-cs-enumeration-via-attack-tool
Severity: Low
Type: analytics_bioc
MITRE: Account Discovery (T1087), Steal or Forge Authentication Certificates (T1649)
Tactics: Discovery (TA0007), Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: LDAP Analytics (Client), LDAP Analytics (Server), Active Directory Certificate Services Analytics

A user sent a suspicious AD CS enumeration query via LDAP. The query is associated with an AD CS LDAP enumeration tool that may be used during attacks against the organization.

## Goal

An attacker is attempting to enumerate Active Directory.

## Response

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Wide search queries (often using wildcards) tend to be more suspicious. In our case, we are looking for targeted search queries.

## Variation 1: Abnormal LDAP AD CS Enumeration via Attack Tool

Name: Abnormal LDAP AD CS Enumeration via Attack Tool
Severity: Medium
