# Unusual access to the Windows Internal Database on an ADFS server

ID: analytics/unusual-access-to-the-windows-internal-database-on-an-adfs-server
Severity: Informational
Type: analytics_bioc
MITRE: Credentials from Password Stores (T1555)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

The Windows Internal Database (WID) was queried in an unusual way on an ADFS server.

## Goal

Attackers can attempt to extract and decrypt the ADFS certificate that is used to sign SAML tokens, and fabricate a new SAML token.

## Response

See whether this was a legitimate action. Follow the causality chain/user/host activities. Monitor suspicious LDAP queries to the ADFS container in Active Directory. Check the possibility of a compromised ADFS server. Check for unusual Azure AD authentications. Check for unusual logins.

## Variation 1: Suspicious access to the Windows Internal Database on an ADFS server

Name: Suspicious access to the Windows Internal Database on an ADFS server
Severity: Low
