# Uncommon Node.js package initiated communication to an external host
Sev: Low
Tactic: Initial Access (TA0001)
Tech: Supply Chain Compromise: Compromise Software Dependencies and Development Tools (T1195.001)
ReqData: XDR Agent
Tags: Malicious Packages Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-node-js-package-initiated-communication-to-an-external-host

## Description

An npm package executed by node.exe/bun.exe initiated an outbound connection to an external host that is rarely contacted by that package within the organization. Such abnormal connections can indicate supply-chain compromise (e.g. malicious postinstall scripts), but also command-and-control, data exfiltration, or other unexpected outbound activity.

## Attacker's goals

Abuse an npm package executed by node.exe/bun.exe (e.g. via a malicious postinstall script) to establish command and control or exfiltrate data to a rarely-seen external host.

## Investigative actions

Review the full command line used by the package. Check the reputation of the external destination host. Verify whether the npm package is legitimate and expected on the host.

## Variations (fields that differ from the rule above)

### Uncommon Node.js package initiated communication to an external host reaching a rare external host

### Uncommon Node.js package initiated communication to an external host from a package with limited destination diversity

### Uncommon Node.js package initiated communication to an external host over HTTP on a non-standard port
