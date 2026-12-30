# Key credential attribute modification

ID: analytics/key-credential-attribute-modification
Severity: Informational
Type: analytics_bioc
MITRE: Modify Authentication Process (T1556)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Active Directory Certificate Services Analytics

A user modified the msDS-KeyCredentialLink attribute for an account, which may indicate a shadow credentials attack.

## Goal

An attacker may be attempting to add shadow credentials to an account, gaining persistent unauthorized access.

## Response

Follow further PKINIT authentication activity by the modified identity.* Verify if Windows Hello for Business is enabled, as this is a common benign cause for this activity.* Check if the modified credential maps to an existing device ID in Entra ID.* Examine recent activity from the user account, including logon patterns and privilege changes.

## Variation 1: Possible shadow credentials addition

Name: Possible shadow credentials addition
Severity: Medium

## Variation 2: Key credential attribute addition

Name: Key credential attribute addition
Severity: Low
