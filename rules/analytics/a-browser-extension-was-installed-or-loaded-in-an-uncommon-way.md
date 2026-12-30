# A browser extension was installed or loaded in an uncommon way

ID: analytics/a-browser-extension-was-installed-or-loaded-in-an-uncommon-way
Severity: Informational
Type: analytics_bioc
MITRE: Software Extensions: Browser Extensions (T1176.001)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Chromium Extensions Analytics

A browser extension was installed or loaded in an uncommon way.

## Goal

Gain persistency on a machine and steal sensitive browsing data.

## Response

Investigate the extension files and the process that installed them. Check if this extension is currently present at the relevant extensions web store by looking up for its extension ID.

## Variation 1: A browser was forced to load an extension using a special command line argument

Name: A browser was forced to load an extension using a special command line argument
Severity: Low
Description: A browser was forced to load an extension using a special command line argument, an uncommon method.

## Variation 2: A browser extension was installed or loaded in an uncommon way by a LOLBIN process

Name: A browser extension was installed or loaded in an uncommon way by a LOLBIN process
Severity: Low

## Variation 3: A browser extension was installed or loaded in an uncommon way by an uncommon process

Name: A browser extension was installed or loaded in an uncommon way by an uncommon process
Severity: Low
