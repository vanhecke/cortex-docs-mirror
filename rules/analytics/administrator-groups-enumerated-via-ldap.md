# Administrator groups enumerated via LDAP
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LDAP Analytics (Client)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/administrator-groups-enumerated-via-ldap

## Description

An LDAP search query that collects information about administrators was executed. This may be indicative of Active Directory domain enumeration, which can be used to perform attacks against the organization.

## Attacker's goals

An attacker is attempting to enumerate Active Directory.

## Investigative actions

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators.
