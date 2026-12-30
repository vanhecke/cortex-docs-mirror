# SaaS application authorized with suspicious name resembling a trusted service

ID: analytics/saas-application-authorized-with-suspicious-name-resembling-a-trusted-service
Severity: Low
Type: analytics_bioc
MITRE: Phishing (T1566), Cloud Application Integration (T1671), Steal Application Access Token (T1528)
Tactics: Initial Access (TA0001), Persistence (TA0003), Credential Access (TA0006)
Data sources: Google Workspace Audit Logs, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace, Slack

A user authorized an OAuth application with a name designed to mimic a trusted service. Threat actors use deceptive naming in illicit consent grant attacks to trick users into granting broad permissions, enabling unauthorized data access and persistent account control without credentials.

## Goal

An adversary is using a deceptive naming convention for an application to trick users or administrators into granting illicit OAuth consent. This allows the adversary to establish persistent access to the environment, bypass multi-factor authentication (MFA), and extract sensitive data using delegated permissions.

## Response

Review the application display name and compare it to the legitimate service to confirm malicious typosquatting. Audit the OAuth permissions (API scopes) granted to the application, looking for high-risk access. Check tenant logs to see if other users have also authorized this suspicious application. Investigate the authorizing user recent activity to determine if their account was compromised before granting consent. If the application is confirmed malicious, immediately revoke the application access and remove the enterprise application from the tenant.

## Variation 1: SaaS application authorized with name nearly identical to a trusted service

Name: SaaS application authorized with name nearly identical to a trusted service
Severity: Medium
Description: A user authorized a SaaS application whose display name differs by only one character from a known trusted service. This is a strong indicator of an OAuth consent phishing attack using homoglyph or typosquatting techniques.
