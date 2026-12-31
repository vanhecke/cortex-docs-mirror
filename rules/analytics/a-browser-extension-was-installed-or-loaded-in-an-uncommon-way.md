# A browser extension was installed or loaded in an uncommon way
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Software Extensions: Browser Extensions (T1176.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Chromium Extensions Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-browser-extension-was-installed-or-loaded-in-an-uncommon-way

## Description

A browser extension was installed or loaded in an uncommon way.

## Attacker's goals

Gain persistency on a machine and steal sensitive browsing data.

## Investigative actions

Investigate the extension files and the process that installed them. Check if this extension is currently present at the relevant extensions web store by looking up for its extension ID.

## Variations (fields that differ from the rule above)

### A browser was forced to load an extension using a special command line argument
Sev: Low

**Description:**
A browser was forced to load an extension using a special command line argument, an uncommon method.

### A browser extension was installed or loaded in an uncommon way by a LOLBIN process
Sev: Low

### A browser extension was installed or loaded in an uncommon way by an uncommon process
Sev: Low
