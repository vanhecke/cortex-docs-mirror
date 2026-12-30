# Chrome Extension Installed By User

ID: analytics/chrome-extension-installed-by-user
Severity: Informational
Type: analytics_bioc
MITRE: Supply Chain Compromise: Compromise Software Dependencies and Development Tools (T1195.001), Software Extensions: Browser Extensions (T1176.001)
Tactics: Initial Access (TA0001), Persistence (TA0003)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace

A Chrome extension was installed or updated by a Google Workspace user.

## Goal

Adversaries may leverage browser extensions installation to gain Initial Access and Persistence, enabling them to intercept credentials and hijack active web sessions.

## Response

Review the extension installed, it's OAuth scopes, reputation and permissions. Analyze subsequent network traffic from the user's device or browser for connections to newly registered domains. Investigate the source IP and identity for previous malicious activity or anomalies.
