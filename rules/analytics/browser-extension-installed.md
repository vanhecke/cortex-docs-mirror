# Browser Extension Installed
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Software Extensions: Browser Extensions (T1176.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Chromium Extensions Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/browser-extension-installed

## Description

Uncommon browser extension installed.

## Attacker's goals

Establish persistent access to victim systems through Chromium-based browser, steal sensitive data such credentials, cookies hijacking and financial data.

## Investigative actions

Investigate the extension and how it was loaded. Check if this extension is currently present at the relevant extensions web store by looking up for its extension ID.

## Variations (fields that differ from the rule above)

### Uncommon Browser Extension Installed by an AI agent
Sev: Low

### Uncommon Browser Extension Installed
Sev: Low
