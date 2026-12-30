# Unusual Azure AD sync module load

ID: analytics/unusual-azure-ad-sync-module-load
Severity: Low
Type: analytics_bioc
MITRE: OS Credential Dumping (T1003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Modules: Identity Threat Module

A process that does not usually load the Azure AD Sync mcrypt.dll loaded the module.

## Goal

Attackers can abuse the Azure AD Connect database files to get access to the AD Sync account. The AD Sync account is a highly privileged account that can perform a DCSync and get access to on-premise password hashes.

## Response

See whether this was a legitimate action. Follow process/user/host activities. Follow unusual actions of the AD Sync user. Check for unusual Azure AD authentications. Check for a possible DCSync.

## Variation 1: Unusual Azure AD sync module load by suspicious process

Name: Unusual Azure AD sync module load by suspicious process
Severity: Medium
Description: A suspicious process that does not usually load the Azure AD Sync mcrypt.dll loaded the module.
