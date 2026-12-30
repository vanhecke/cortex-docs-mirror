# Unusual ADConnect database file access

ID: analytics/unusual-adconnect-database-file-access
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials (T1552)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An unusual process accessed the ADConnect database files.

## Goal

Attackers can abuse the Azure AD Connect database files to get access to the AD Sync account. The AD Sync account is a highly privileged account that can perform a DCSync and get access to on-premise password hashes.

## Response

See whether this was a legitimate action. Follow process/user/host activities. Follow unusual actions of the AD Sync user. Check for unusual Azure AD authentications. Check for a possible DCSync.

## Variation 1: Suspicious access to ADConnect database file

Name: Suspicious access to ADConnect database file
Severity: Medium
Description: An unusual process accessed the ADConnect database files with some suspicious characteristics that flagged this access attempt as a suspicious.

## Variation 2: Access to ADConnect database file by an unsigned or unusual process

Name: Access to ADConnect database file by an unsigned or unusual process
Severity: Low
Description: An unusual process accessed the ADConnect database files with some suspicious characteristics that flagged this access attempt as a suspicious access.
