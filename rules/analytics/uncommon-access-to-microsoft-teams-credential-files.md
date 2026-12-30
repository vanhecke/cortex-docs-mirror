# Uncommon access to Microsoft Teams credential files

ID: analytics/uncommon-access-to-microsoft-teams-credential-files
Severity: Low
Type: analytics_bioc
MITRE: Unsecured Credentials (T1552)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Sensitive Microsoft Teams credential files were accessed.

## Goal

Accessing these files is done by attackers to collect user credentials.

## Response

Investigate the actor process to determine if it was used for legitimate purposes or malicious activity.

## Variation 1: Uncommon access to Microsoft Teams credential files by an unsigned and unpopular process

Name: Uncommon access to Microsoft Teams credential files by an unsigned and unpopular process
Description: Sensitive Microsoft Teams credential files were accessed. by an unsigned and unpopular process.
