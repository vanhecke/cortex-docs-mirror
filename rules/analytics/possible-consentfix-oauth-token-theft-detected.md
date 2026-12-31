# Possible ConsentFix - OAuth Token Theft Detected
Sev: Informational
Tactic: Initial Access (TA0001); Credential Access (TA0006); Execution (TA0002)
Tech: Phishing (T1566); User Execution: Malicious Link (T1204.001); Steal Application Access Token (T1528)
ReqData: AzureAD
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-consentfix-oauth-token-theft-detected

## Description

Detection of potential OAuth token theft via a forced 'localhost' redirect and first-party app abuse. This indicates an attacker has likely bypassed MFA to hijack a user's cloud session.

## Attacker's goals

Bypass identity trust controls to gain persistent unauthorized access to cloud resources.

## Investigative actions

Check for successful logins to Azure CLI or PowerShell from anomalous IPs. Review sign-in logs for User-Agents associated with CLI tools or scripts. Revoke all active OAuth refresh tokens for the user immediately.

## Variations (fields that differ from the rule above)

### OAuth Token Theft - Potential Session Hijacking Detected from new ASN
Sev: Low
