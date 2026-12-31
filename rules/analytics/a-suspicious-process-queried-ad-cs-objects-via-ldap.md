# A suspicious process queried AD CS objects via LDAP
Sev: Informational
Tactic: Discovery (TA0007); Credential Access (TA0006)
Tech: File and Directory Discovery (T1083); Steal or Forge Authentication Certificates (T1649)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: LDAP Analytics (Client), Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-suspicious-process-queried-ad-cs-objects-via-ldap

## Description

A suspicious process queried AD CS objects via LDAP.

## Attacker's goals

An attacker might look for AD CS servers, certificate templates or request certificates. With the wrong setting or loose vulnerable templates or enabled enrollment, the attacker will be able to authenticate as users on the network.

## Investigative actions

Check if the LDAP search query was allowed for the user (logged on at event time) or process. Investigate the LDAP search query for any suspicious indicators.

## Variations (fields that differ from the rule above)

### A user suspiciously queried AD CS objects via LDAP
Sev: Low

**Description:**
A user suspiciously queried AD CS objects via LDAP.
