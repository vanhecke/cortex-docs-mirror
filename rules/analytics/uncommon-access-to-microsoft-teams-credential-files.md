# Uncommon access to Microsoft Teams credential files
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials (T1552)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-access-to-microsoft-teams-credential-files

## Description

Sensitive Microsoft Teams credential files were accessed.

## Attacker's goals

Accessing these files is done by attackers to collect user credentials.

## Investigative actions

Investigate the actor process to determine if it was used for legitimate purposes or malicious activity.

## Variations (fields that differ from the rule above)

### Uncommon access to Microsoft Teams credential files by an unsigned and unpopular process

**Description:**
Sensitive Microsoft Teams credential files were accessed. by an unsigned and unpopular process.
