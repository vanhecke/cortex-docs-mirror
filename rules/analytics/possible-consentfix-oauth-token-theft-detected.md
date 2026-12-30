# Possible ConsentFix - OAuth Token Theft Detected

ID: analytics/possible-consentfix-oauth-token-theft-detected
Severity: Informational
Type: analytics
MITRE: Phishing (T1566), User Execution: Malicious Link (T1204.001), Steal Application Access Token (T1528)
Tactics: Initial Access (TA0001), Credential Access (TA0006), Execution (TA0002)
Data sources: AzureAD
Modules: Identity Threat Module, SaaS Threat Detection

Detection of potential OAuth token theft via a forced 'localhost' redirect and first-party app abuse. This indicates an attacker has likely bypassed MFA to hijack a user's cloud session.

## Goal

Bypass identity trust controls to gain persistent unauthorized access to cloud resources.

## Response

Check for successful logins to Azure CLI or PowerShell from anomalous IPs. Review sign-in logs for User-Agents associated with CLI tools or scripts. Revoke all active OAuth refresh tokens for the user immediately.

## Variation 1: OAuth Token Theft - Potential Session Hijacking Detected from new ASN

Name: OAuth Token Theft - Potential Session Hijacking Detected from new ASN
Severity: Low
