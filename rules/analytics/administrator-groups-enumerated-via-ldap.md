# Administrator groups enumerated via LDAP

ID: analytics/administrator-groups-enumerated-via-ldap
Severity: Informational
Type: analytics_bioc
MITRE: Account Discovery (T1087)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LDAP Analytics (Client)

An LDAP search query that collects information about administrators was executed. This may be indicative of Active Directory domain enumeration, which can be used to perform attacks against the organization.

## Goal

An attacker is attempting to enumerate Active Directory.

## Response

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators.
