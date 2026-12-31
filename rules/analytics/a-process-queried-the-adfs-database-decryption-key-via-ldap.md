# A process queried the ADFS database decryption key via LDAP
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Steal or Forge Authentication Certificates (T1649)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: LDAP Analytics (Client), LDAP Analytics (Server), Active Directory Federation Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-process-queried-the-adfs-database-decryption-key-via-ldap

## Description

A process queried the ADFS database decryption key (DKM key) via LDAP.

## Attacker's goals

An attacker wanting to perform a golden SAML attack will want to steal the ADFS token-signing certificates. To steal the token-signing certificates, the attacker will need to access the ADFS database To access the encrypted ADFS database, an attacker will attempt to retrieve the decryption key via an LDAP query.

## Investigative actions

Check if the LDAP search query was allowed for the user (logged on at event time) or process. Check for unusual ADFS logins. Check the process that initiated the query. Investigate the LDAP search query for any suspicious indicators.

## Variations (fields that differ from the rule above)

### LDAP query explicitly queried the ADFS database decryption key (DKM key)
Sev: Medium

### A process explicitly queried the ADFS database decryption key (DKM key) via LDAP
Sev: Medium

### LDAP query queried the ADFS database decryption key (DKM key)
