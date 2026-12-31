# Key credential attribute modification
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Modify Authentication Process (T1556)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/key-credential-attribute-modification

## Description

A user modified the msDS-KeyCredentialLink attribute for an account, which may indicate a shadow credentials attack.

## Attacker's goals

An attacker may be attempting to add shadow credentials to an account, gaining persistent unauthorized access.

## Investigative actions

Follow further PKINIT authentication activity by the modified identity.* Verify if Windows Hello for Business is enabled, as this is a common benign cause for this activity.* Check if the modified credential maps to an existing device ID in Entra ID.* Examine recent activity from the user account, including logon patterns and privilege changes.

## Variations (fields that differ from the rule above)

### Possible shadow credentials addition
Sev: Medium

### Key credential attribute addition
Sev: Low
