# Browser Extension Installed

ID: analytics/browser-extension-installed
Severity: Informational
Type: analytics_bioc
MITRE: Software Extensions: Browser Extensions (T1176.001)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Chromium Extensions Analytics

Uncommon browser extension installed.

## Goal

Establish persistent access to victim systems through Chromium-based browser, steal sensitive data such credentials, cookies hijacking and financial data.

## Response

Investigate the extension and how it was loaded. Check if this extension is currently present at the relevant extensions web store by looking up for its extension ID.

## Variation 1: Uncommon Browser Extension Installed by an AI agent

Name: Uncommon Browser Extension Installed by an AI agent
Severity: Low

## Variation 2: Uncommon Browser Extension Installed

Name: Uncommon Browser Extension Installed
Severity: Low
