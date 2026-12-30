# Invalid SAML Detected

ID: analytics/invalid-saml-detected
Severity: Informational
Type: analytics_bioc
MITRE: Forge Web Credentials: SAML Tokens (T1606.002)
Tactics: Credential Access (TA0006)
Data sources: AzureAD, Okta
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Active Directory Federation Services Analytics

A user attempted to sign in using an invalid SAML. This might indicate a Golden SAML attack.

## Goal

An attacker might forge a valid SAML token to impersonate other user accounts. This is used to gain persistent, unauthorized access to cloud resources, and bypassing MFA.

## Response

Check for recent changes to the SAML signing certificate on both the Identity Provider and the Service Provider to rule out a configuration drift or expiration issue. Check for other correlated alerts on on-premises systems that may be related to the Golden SAML attack. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity).

## Variation 1: Suspicious Invalid SAML Detected

Name: Suspicious Invalid SAML Detected
Severity: Low
