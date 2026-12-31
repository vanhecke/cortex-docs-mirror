# Unusual ADConnect database file access
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials (T1552)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-adconnect-database-file-access

## Description

An unusual process accessed the ADConnect database files.

## Attacker's goals

Attackers can abuse the Azure AD Connect database files to get access to the AD Sync account. The AD Sync account is a highly privileged account that can perform a DCSync and get access to on-premise password hashes.

## Investigative actions

See whether this was a legitimate action. Follow process/user/host activities. Follow unusual actions of the AD Sync user. Check for unusual Azure AD authentications. Check for a possible DCSync.

## Variations (fields that differ from the rule above)

### Suspicious access to ADConnect database file
Sev: Medium

**Description:**
An unusual process accessed the ADConnect database files with some suspicious characteristics that flagged this access attempt as a suspicious.

### Access to ADConnect database file by an unsigned or unusual process
Sev: Low

**Description:**
An unusual process accessed the ADConnect database files with some suspicious characteristics that flagged this access attempt as a suspicious access.
