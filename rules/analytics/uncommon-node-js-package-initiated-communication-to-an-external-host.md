# Uncommon Node.js package initiated communication to an external host

ID: analytics/uncommon-node-js-package-initiated-communication-to-an-external-host
Severity: Low
Type: analytics_bioc
MITRE: Supply Chain Compromise: Compromise Software Dependencies and Development Tools (T1195.001)
Tactics: Initial Access (TA0001)
Data sources: XDR Agent
Tags: Malicious Packages Analytics

An npm package executed by node.exe/bun.exe initiated an outbound connection to an external host that is rarely contacted by that package within the organization. Such abnormal connections can indicate supply-chain compromise (e.g. malicious postinstall scripts), but also command-and-control, data exfiltration, or other unexpected outbound activity.

## Goal

Abuse an npm package executed by node.exe/bun.exe (e.g. via a malicious postinstall script) to establish command and control or exfiltrate data to a rarely-seen external host.

## Response

Review the full command line used by the package. Check the reputation of the external destination host. Verify whether the npm package is legitimate and expected on the host.

## Variation 1: Uncommon Node.js package initiated communication to an external host reaching a rare external host

Name: Uncommon Node.js package initiated communication to an external host reaching a rare external host

## Variation 2: Uncommon Node.js package initiated communication to an external host from a package with limited destination diversity

Name: Uncommon Node.js package initiated communication to an external host from a package with limited destination diversity

## Variation 3: Uncommon Node.js package initiated communication to an external host over HTTP on a non-standard port

Name: Uncommon Node.js package initiated communication to an external host over HTTP on a non-standard port
