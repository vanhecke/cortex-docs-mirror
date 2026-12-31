# Unusual access to the Windows Internal Database on an ADFS server
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Credentials from Password Stores (T1555)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-access-to-the-windows-internal-database-on-an-adfs-server

## Description

The Windows Internal Database (WID) was queried in an unusual way on an ADFS server.

## Attacker's goals

Attackers can attempt to extract and decrypt the ADFS certificate that is used to sign SAML tokens, and fabricate a new SAML token.

## Investigative actions

See whether this was a legitimate action. Follow the causality chain/user/host activities. Monitor suspicious LDAP queries to the ADFS container in Active Directory. Check the possibility of a compromised ADFS server. Check for unusual Azure AD authentications. Check for unusual logins.

## Variations (fields that differ from the rule above)

### Suspicious access to the Windows Internal Database on an ADFS server
Sev: Low
