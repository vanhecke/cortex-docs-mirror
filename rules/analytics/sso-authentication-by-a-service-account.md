# SSO authentication by a service account

ID: analytics/sso-authentication-by-a-service-account
Severity: Low
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics
Tags: Non-Human Identity Analytics

A service account successfully authenticated via SSO.

## Goal

Use an account that has access to resources to move laterally in the network and access privileged resources.

## Response

Check whether the account has done any administrative actions it should not usually do. Look for more logins and authentications by the account throughout the network.

## Variation 1: Rare non-interactive SSO authentication by a service account

Name: Rare non-interactive SSO authentication by a service account
Severity: Informational

## Variation 2: SSO authentication by a service account via a suspicious IP

Name: SSO authentication by a service account via a suspicious IP

## Variation 3: First time SSO authentication by a service account

Name: First time SSO authentication by a service account
Severity: Medium
Description: A service account successfully authenticated via SSO for the first time over the past 30 days.
