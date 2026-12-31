# Unusual Azure AD sync module load
Sev: Low
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping (T1003)
ReqData: XDR Agent
DetMods: Identity Threat Module
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-azure-ad-sync-module-load

## Description

A process that does not usually load the Azure AD Sync mcrypt.dll loaded the module.

## Attacker's goals

Attackers can abuse the Azure AD Connect database files to get access to the AD Sync account. The AD Sync account is a highly privileged account that can perform a DCSync and get access to on-premise password hashes.

## Investigative actions

See whether this was a legitimate action. Follow process/user/host activities. Follow unusual actions of the AD Sync user. Check for unusual Azure AD authentications. Check for a possible DCSync.

## Variations (fields that differ from the rule above)

### Unusual Azure AD sync module load by suspicious process
Sev: Medium

**Description:**
A suspicious process that does not usually load the Azure AD Sync mcrypt.dll loaded the module.
