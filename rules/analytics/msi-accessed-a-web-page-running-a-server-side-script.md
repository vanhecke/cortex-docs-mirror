# MSI accessed a web page running a server-side script

ID: analytics/msi-accessed-a-web-page-running-a-server-side-script
Severity: Informational
Type: analytics_bioc
MITRE: System Binary Proxy Execution (T1218)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

The Microsoft installer command line included a URL to a web page running a server-side script, which is suspicious.

## Goal

An attacker may use this technique to install a malicious tool from a remote server.

## Response

Check whether the URL is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: MSI accessed a web page running a server-side script

Severity: High
Description: MSI on an internet-facing server accessed a web page running a server-side script.
