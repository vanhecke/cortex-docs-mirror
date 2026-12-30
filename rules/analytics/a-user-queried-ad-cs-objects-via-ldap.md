# A user queried AD CS objects via LDAP

ID: analytics/a-user-queried-ad-cs-objects-via-ldap
Severity: Informational
Type: analytics_bioc
MITRE: File and Directory Discovery (T1083), Steal or Forge Authentication Certificates (T1649)
Tactics: Discovery (TA0007), Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: LDAP Analytics (Server), Active Directory Certificate Services Analytics

A user queried AD CS objects via LDAP.

## Goal

An attacker might look for AD CS servers, certificate templates or request certificates. With the wrong setting or loose vulnerable templates or enabled enrollment, the attacker will be able to authenticate as users on the network.

## Response

Check if the LDAP search query was allowed for the user (logged on at event time). Investigate the LDAP search query for any suspicious indicators.

## Variation 1: A user enumerated AD CS objects using suspicious LDAP query

Name: A user enumerated AD CS objects using suspicious LDAP query
Severity: Low
Description: A user enumerated AD CS objects using suspicious LDAP query.
