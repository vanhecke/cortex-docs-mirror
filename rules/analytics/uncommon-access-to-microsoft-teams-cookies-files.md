# Uncommon access to Microsoft Teams cookies files
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Credentials from Password Stores (T1555); Steal Application Access Token (T1528)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Microsoft Teams
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-access-to-microsoft-teams-cookies-files

## Description

Sensitive Microsoft Teams cookies files were accessed.

## Attacker's goals

Attacker may access credentials files and steal application access tokens to gain remote access.

## Investigative actions

Investigate the actor process to determine if it was used for legitimate purposes or malicious activity. Review the host for any additional unusual activity. Investigate the Graph API calls followed by the user that might be related.

## Variations (fields that differ from the rule above)

### Suspicious uncommon access to Microsoft Teams cookies files
Sev: Low

**Description:**
Sensitive Microsoft Teams cookies files were accessed by a suspicious process.
