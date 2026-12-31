# Modification of the AD FS IdentityServer configuration file
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Hijack Execution Flow (T1574)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Active Directory Federation Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/modification-of-the-ad-fs-identityserver-configuration-file

## Description

The AD FS service configuration file was modified.

## Attacker's goals

The attacker's goal is to establish a persistent, high-privilege backdoor by forcing the service to load a malicious configuration that enables remote code execution and the bypass of security controls like MFA.

## Investigative actions

Check if the AD FS service was stopped or restarted around the time of modification. Investigate the process and user that performed the write operation for signs of compromise.

## Variations (fields that differ from the rule above)

### Suspicious Modification of the AD FS IdentityServer configuration file
Sev: Low
