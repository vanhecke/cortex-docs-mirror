# SSO sign-in with suspicious user agent
Sev: Informational
Tactic: Initial Access (TA0001); Credential Access (TA0006)
Tech: Valid Accounts (T1078); Valid Accounts: Domain Accounts (T1078.002); Forge Web Credentials: SAML Tokens (T1606.002)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Okta; OneLogin; PingOne
DetMods: Identity Analytics, Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/sso-sign-in-with-suspicious-user-agent

## Description

SSO authentication was observed featuring request headers matching signatures associated with known offensive security frameworks. This behavior typically indicates an adversary interacting directly with identity provider APIs rather than standard browser or administrative interfaces.

## Attacker's goals

An adversary may interact with identity infrastructure APIs using automated offensive toolkits, which can aid in conducting rapid tenant enumeration and harvesting credentials while establishing persistent unauthorized access to the environment.

## Investigative actions

Verify whether the authentication aligns with an authorized red-team exercise or scheduled administrative testing. Correlate the affected user account and source IP address to identify concurrent modifications to the identity infrastructure, such as changes to domain federation, multi-factor authentication (MFA) configurations, privileged role assignments, or application consents. Revoke all active session tokens and initiate a credential rotation for the compromised identity if the activity is confirmed to be malicious.

## Variations (fields that differ from the rule above)

### SSO sign-in with suspicious user agent with suspicious characteristics
Sev: Medium

### SSO sign-in with suspicious user agent with valid credentials
Sev: Low
