# MSI accessed a web page running a server-side script
Sev: Informational
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution (T1218)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/msi-accessed-a-web-page-running-a-server-side-script

## Description

The Microsoft installer command line included a URL to a web page running a server-side script, which is suspicious.

## Attacker's goals

An attacker may use this technique to install a malicious tool from a remote server.

## Investigative actions

Check whether the URL is benign and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### MSI accessed a web page running a server-side script
Sev: High

**Description:**
MSI on an internet-facing server accessed a web page running a server-side script.
