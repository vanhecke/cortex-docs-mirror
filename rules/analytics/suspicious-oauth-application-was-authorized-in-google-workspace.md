# Suspicious OAuth application was authorized in Google Workspace
Sev: Informational
Tactic: Initial Access (TA0001); Persistence (TA0003)
Tech: Phishing (T1566); Cloud Application Integration (T1671)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-oauth-application-was-authorized-in-google-workspace

## Description

A Google Workspace user authorized a new application with sensitive or restricted scopes.

## Attacker's goals

Adversaries may manipulate users into authorizing malicious applications to gain access to their data or to maintain persistence.

## Investigative actions

Review the application's reputation and the scopes it requested. Verify if the user intended to authorize this application. Follow the application's activity and consider revoking the application access.

## Variations (fields that differ from the rule above)

### Possible OAuth application consent phishing with sensitive permissions in Google Workspace
Sev: Low

**Description:**
A user authorized a rare application with sensitive scopes in Google Workspace.
