# Unusual access to the AD Sync credential files
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Credentials from Password Stores (T1555)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-access-to-the-ad-sync-credential-files

## Description

The AD Sync credential files were accessed in an unusual way.

## Attacker's goals

Extracting and decrypting stored Azure AD and Active Directory credentials from Azure AD Connect servers.

## Investigative actions

See whether this was a legitimate action. Follow the causality chain/user/host activities. Follow unusual actions of the AD Sync user. Check for remote SMB connections to the agent. Check for unusual Azure AD authentications. Check if this happened on other endpoints. Check for unusual logins.

## Variations (fields that differ from the rule above)

### Suspicious process access to the AD Sync credential files
Sev: Medium

### An abnormal process accessed the AD Sync credential files
