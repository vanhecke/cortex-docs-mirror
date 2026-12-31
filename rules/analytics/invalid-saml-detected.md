# Invalid SAML Detected
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Forge Web Credentials: SAML Tokens (T1606.002)
ReqData: AzureAD; Okta
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Active Directory Federation Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/invalid-saml-detected

## Description

A user attempted to sign in using an invalid SAML. This might indicate a Golden SAML attack.

## Attacker's goals

An attacker might forge a valid SAML token to impersonate other user accounts. This is used to gain persistent, unauthorized access to cloud resources, and bypassing MFA.

## Investigative actions

Check for recent changes to the SAML signing certificate on both the Identity Provider and the Service Provider to rule out a configuration drift or expiration issue. Check for other correlated alerts on on-premises systems that may be related to the Golden SAML attack. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity).

## Variations (fields that differ from the rule above)

### Suspicious Invalid SAML Detected
Sev: Low
