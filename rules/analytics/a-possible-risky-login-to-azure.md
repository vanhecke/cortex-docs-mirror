# A possible risky login to Azure
Sev: Informational
Tactic: Initial Access (TA0001); Resource Development (TA0042)
Tech: Compromise Accounts (T1586); Valid Accounts (T1078)
ReqData: AzureAD
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-possible-risky-login-to-azure

## Description

A risky sign-in attempt was observed in Azure.

## Attacker's goals

An attacker is attempting to compromise an Azure account by exploiting weak or guessed passwords for initial access.

## Investigative actions

Monitor the user account for indications of compromise, such as irregular login patterns or atypical activities. Reach out to the user to confirm the legitimacy of the recent password reset activity. Continue monitoring the account for any subsequent actions that may indicate suspicious behavior.

## Variations (fields that differ from the rule above)

### Azure Risky Login with Suspicious Characteristics via a suspicious IP
Sev: Medium

### Azure Risky Login with Suspicious Characteristics
Sev: Low

### Azure-Defined High-Risk Login Attempt
Sev: Low
