# ADFS DKM Key Access
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Forge Web Credentials: SAML Tokens (T1606.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Threat Module
Tags: Active Directory Federation Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/adfs-dkm-key-access

## Description

ADFS DKM key attribute (thumbnailphoto) access in AD container, potential Golden SAML token forging attempt.

## Attacker's goals

The attack goal is to forge a valid SAML token to impersonate any user and gain persistent, unauthorized access to cloud resources, effectively bypassing MFA and standard security controls.

## Investigative actions

Check for recent changes to the SAML signing certificate on both the Identity Provider and the Service Provider to rule out a configuration drift or expiration issue. Check for other correlated alerts on on-premises systems that may be related to the Golden SAML attack. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity).
