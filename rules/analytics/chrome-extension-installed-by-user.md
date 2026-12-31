# Chrome Extension Installed By User
Sev: Informational
Tactic: Initial Access (TA0001); Persistence (TA0003)
Tech: Supply Chain Compromise: Compromise Software Dependencies and Development Tools (T1195.001); Software Extensions: Browser Extensions (T1176.001)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/chrome-extension-installed-by-user

## Description

A Chrome extension was installed or updated by a Google Workspace user.

## Attacker's goals

Adversaries may leverage browser extensions installation to gain Initial Access and Persistence, enabling them to intercept credentials and hijack active web sessions.

## Investigative actions

Review the extension installed, it's OAuth scopes, reputation and permissions. Analyze subsequent network traffic from the user's device or browser for connections to newly registered domains. Investigate the source IP and identity for previous malicious activity or anomalies.
