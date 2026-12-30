# Uncommon access to Microsoft Teams cookies files

ID: analytics/uncommon-access-to-microsoft-teams-cookies-files
Severity: Informational
Type: analytics
MITRE: Credentials from Password Stores (T1555), Steal Application Access Token (T1528)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Microsoft Teams

Sensitive Microsoft Teams cookies files were accessed.

## Goal

Attacker may access credentials files and steal application access tokens to gain remote access.

## Response

Investigate the actor process to determine if it was used for legitimate purposes or malicious activity. Review the host for any additional unusual activity. Investigate the Graph API calls followed by the user that might be related.

## Variation 1: Suspicious uncommon access to Microsoft Teams cookies files

Name: Suspicious uncommon access to Microsoft Teams cookies files
Severity: Low
Description: Sensitive Microsoft Teams cookies files were accessed by a suspicious process.
