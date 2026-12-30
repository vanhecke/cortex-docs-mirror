# Modification of the AD FS IdentityServer configuration file

ID: analytics/modification-of-the-ad-fs-identityserver-configuration-file
Severity: Informational
Type: analytics_bioc
MITRE: Hijack Execution Flow (T1574)
Tactics: Stealth (TA0005)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Active Directory Federation Services Analytics

The AD FS service configuration file was modified.

## Goal

The attacker's goal is to establish a persistent, high-privilege backdoor by forcing the service to load a malicious configuration that enables remote code execution and the bypass of security controls like MFA.

## Response

Check if the AD FS service was stopped or restarted around the time of modification. Investigate the process and user that performed the write operation for signs of compromise.

## Variation 1: Suspicious Modification of the AD FS IdentityServer configuration file

Name: Suspicious Modification of the AD FS IdentityServer configuration file
Severity: Low
