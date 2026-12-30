# Unusual access to the AD Sync credential files

ID: analytics/unusual-access-to-the-ad-sync-credential-files
Severity: Low
Type: analytics_bioc
MITRE: Credentials from Password Stores (T1555)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Cloud

The AD Sync credential files were accessed in an unusual way.

## Goal

Extracting and decrypting stored Azure AD and Active Directory credentials from Azure AD Connect servers.

## Response

See whether this was a legitimate action. Follow the causality chain/user/host activities. Follow unusual actions of the AD Sync user. Check for remote SMB connections to the agent. Check for unusual Azure AD authentications. Check if this happened on other endpoints. Check for unusual logins.

## Variation 1: Suspicious process access to the AD Sync credential files

Name: Suspicious process access to the AD Sync credential files
Severity: Medium

## Variation 2: An abnormal process accessed the AD Sync credential files

Name: An abnormal process accessed the AD Sync credential files
