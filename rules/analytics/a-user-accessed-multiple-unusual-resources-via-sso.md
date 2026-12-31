# A user accessed multiple unusual resources via SSO
Sev: Informational
Tactic: Discovery (TA0007); Initial Access (TA0001)
Tech: Valid Accounts (T1078); Cloud Service Dashboard (T1538); Cloud Service Discovery (T1526)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Okta; OneLogin; PingOne
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-accessed-multiple-unusual-resources-via-sso

## Description

A user accessed multiple resources via SSO that are unusual for this user. This may be indicative of a compromised account.

## Attacker's goals

Unusual resources may be accessed for various purposes, including exfiltration, lateral movement, etc.

## Investigative actions

Investigate the resources that were accessed to determine if they were used for legitimate purposes or malicious activity.

## Variations (fields that differ from the rule above)

### A user accessed multiple resources via SSO using an anonymized proxy
Sev: Medium

**Description:**
A user accessed multiple resources via SSO, using an anonymized proxy, that are unusual for this user. This may be indicative of a compromised account.

### A user accessed multiple unusual resources via SSO with at least one IP tagged as a suspicious IP
Sev: Low

### Suspicious user access to multiple resources via SSO
Sev: Low

### Multiple Resource Access from a New IP via SSO
Sev: Low
