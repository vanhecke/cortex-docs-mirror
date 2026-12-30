# First SSO Resource Access in the Organization

ID: analytics/first-sso-resource-access-in-the-organization
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002), Cloud Service Discovery (T1526)
Tactics: Initial Access (TA0001), Discovery (TA0007)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Okta, OneLogin, PingOne
Modules: Identity Analytics

A resource was accessed for the first time via SSO.

## Goal

Use a possibly compromised account to access privileged resources.

## Response

Confirm that the activity is benign (e.g. this is a newly approved resource). Follow further actions done by the user that attempted to access the resource.

## Variation 1: Abnormal first access to a resource via SSO in the organization

Name: Abnormal first access to a resource via SSO in the organization
Severity: Low
Description: A resource was accessed for the first time via SSO with suspicious characteristics.
