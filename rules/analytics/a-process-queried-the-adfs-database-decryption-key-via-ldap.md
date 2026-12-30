# A process queried the ADFS database decryption key via LDAP

ID: analytics/a-process-queried-the-adfs-database-decryption-key-via-ldap
Severity: Low
Type: analytics_bioc
MITRE: Steal or Forge Authentication Certificates (T1649)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: LDAP Analytics (Client), LDAP Analytics (Server), Active Directory Federation Services Analytics

A process queried the ADFS database decryption key (DKM key) via LDAP.

## Goal

An attacker wanting to perform a golden SAML attack will want to steal the ADFS token-signing certificates. To steal the token-signing certificates, the attacker will need to access the ADFS database To access the encrypted ADFS database, an attacker will attempt to retrieve the decryption key via an LDAP query.

## Response

Check if the LDAP search query was allowed for the user (logged on at event time) or process. Check for unusual ADFS logins. Check the process that initiated the query. Investigate the LDAP search query for any suspicious indicators.

## Variation 1: LDAP query explicitly queried the ADFS database decryption key (DKM key)

Name: LDAP query explicitly queried the ADFS database decryption key (DKM key)
Severity: Medium

## Variation 2: A process explicitly queried the ADFS database decryption key (DKM key) via LDAP

Name: A process explicitly queried the ADFS database decryption key (DKM key) via LDAP
Severity: Medium

## Variation 3: LDAP query queried the ADFS database decryption key (DKM key)

Name: LDAP query queried the ADFS database decryption key (DKM key)
