# First SSO Resource Access in the Organization
Sev: Informational
Tactic: Initial Access (TA0001); Discovery (TA0007)
Tech: Valid Accounts: Domain Accounts (T1078.002); Cloud Service Discovery (T1526)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Okta; OneLogin; PingOne
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-sso-resource-access-in-the-organization

## Description

A resource was accessed for the first time via SSO.

## Attacker's goals

Use a possibly compromised account to access privileged resources.

## Investigative actions

Confirm that the activity is benign (e.g. this is a newly approved resource). Follow further actions done by the user that attempted to access the resource.

## Variations (fields that differ from the rule above)

### Abnormal first access to a resource via SSO in the organization
Sev: Low

**Description:**
A resource was accessed for the first time via SSO with suspicious characteristics.
