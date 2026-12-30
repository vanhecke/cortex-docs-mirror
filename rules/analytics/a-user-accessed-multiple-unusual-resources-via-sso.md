# A user accessed multiple unusual resources via SSO

ID: analytics/a-user-accessed-multiple-unusual-resources-via-sso
Severity: Informational
Type: analytics
MITRE: Valid Accounts (T1078), Cloud Service Dashboard (T1538), Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007), Initial Access (TA0001)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Okta, OneLogin, PingOne
Modules: Identity Threat Module, SaaS Threat Detection

A user accessed multiple resources via SSO that are unusual for this user. This may be indicative of a compromised account.

## Goal

Unusual resources may be accessed for various purposes, including exfiltration, lateral movement, etc.

## Response

Investigate the resources that were accessed to determine if they were used for legitimate purposes or malicious activity.

## Variation 1: A user accessed multiple resources via SSO using an anonymized proxy

Name: A user accessed multiple resources via SSO using an anonymized proxy
Severity: Medium
Description: A user accessed multiple resources via SSO, using an anonymized proxy, that are unusual for this user. This may be indicative of a compromised account.

## Variation 2: A user accessed multiple unusual resources via SSO with at least one IP tagged as a suspicious IP

Name: A user accessed multiple unusual resources via SSO with at least one IP tagged as a suspicious IP
Severity: Low

## Variation 3: Suspicious user access to multiple resources via SSO

Name: Suspicious user access to multiple resources via SSO
Severity: Low

## Variation 4: Multiple Resource Access from a New IP via SSO

Name: Multiple Resource Access from a New IP via SSO
Severity: Low
