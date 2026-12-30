# A possible risky login to Azure

ID: analytics/a-possible-risky-login-to-azure
Severity: Informational
Type: analytics_bioc
MITRE: Compromise Accounts (T1586), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Resource Development (TA0042)
Data sources: AzureAD
Modules: Identity Analytics

A risky sign-in attempt was observed in Azure.

## Goal

An attacker is attempting to compromise an Azure account by exploiting weak or guessed passwords for initial access.

## Response

Monitor the user account for indications of compromise, such as irregular login patterns or atypical activities. Reach out to the user to confirm the legitimacy of the recent password reset activity. Continue monitoring the account for any subsequent actions that may indicate suspicious behavior.

## Variation 1: Azure Risky Login with Suspicious Characteristics via a suspicious IP

Name: Azure Risky Login with Suspicious Characteristics via a suspicious IP
Severity: Medium

## Variation 2: Azure Risky Login with Suspicious Characteristics

Name: Azure Risky Login with Suspicious Characteristics
Severity: Low

## Variation 3: Azure-Defined High-Risk Login Attempt

Name: Azure-Defined High-Risk Login Attempt
Severity: Low
