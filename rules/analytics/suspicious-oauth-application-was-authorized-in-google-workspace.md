# Suspicious OAuth application was authorized in Google Workspace

ID: analytics/suspicious-oauth-application-was-authorized-in-google-workspace
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566), Cloud Application Integration (T1671)
Tactics: Initial Access (TA0001), Persistence (TA0003)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace, Non-Human Identity Analytics

A Google Workspace user authorized a new application with sensitive or restricted scopes.

## Goal

Adversaries may manipulate users into authorizing malicious applications to gain access to their data or to maintain persistence.

## Response

Review the application's reputation and the scopes it requested. Verify if the user intended to authorize this application. Follow the application's activity and consider revoking the application access.

## Variation 1: Possible OAuth application consent phishing with sensitive permissions in Google Workspace

Name: Possible OAuth application consent phishing with sensitive permissions in Google Workspace
Severity: Low
Description: A user authorized a rare application with sensitive scopes in Google Workspace.
