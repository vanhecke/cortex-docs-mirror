# Uncommon browser extension loaded
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Software Extensions: Browser Extensions (T1176.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Chromium Extensions Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-browser-extension-loaded

## Description

An uncommon browser extension was loaded by a Chromium-based browser.

## Attacker's goals

Gain persistency on a machine and steal sensitive browsing data.

## Investigative actions

Investigate the extension and how it was loaded. Check if this extension is currently present at the relevant extensions web store by looking up for its extension ID.
