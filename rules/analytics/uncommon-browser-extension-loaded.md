# Uncommon browser extension loaded

ID: analytics/uncommon-browser-extension-loaded
Severity: Informational
Type: analytics_bioc
MITRE: Software Extensions: Browser Extensions (T1176.001)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Chromium Extensions Analytics

An uncommon browser extension was loaded by a Chromium-based browser.

## Goal

Gain persistency on a machine and steal sensitive browsing data.

## Response

Investigate the extension and how it was loaded. Check if this extension is currently present at the relevant extensions web store by looking up for its extension ID.
