# Authentication method added to an Azure account
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/authentication-method-added-to-an-azure-account

## Description

An identity attempted to add an Azure authentication method.

## Attacker's goals

An attacker can add an authentication method to an account, so they can have later access to the tenant and resources.

## Investigative actions

Check if the authentication method is legitimate in the organization. Check whether the identity is permitted to perform such actions. Follow the account for possible suspicious or unusual logins.

## Variations (fields that differ from the rule above)

### Suspicious authentication method addition to privileged Azure account
Sev: Medium

**Description:**
A privileged user added an Azure authentication method.

### Suspicious authentication method addition to Azure account
Sev: Low

**Description:**
An identity added an Azure authentication method.
