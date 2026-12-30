# Uncommon communication from an npm package to an external host

ID: analytics/uncommon-communication-from-an-npm-package-to-an-external-host
Severity: Informational
Type: analytics_bioc
MITRE: Supply Chain Compromise: Compromise Software Dependencies and Development Tools (T1195.001), Application Layer Protocol (T1071)
Tactics: Initial Access (TA0001), Command and Control (TA0011)
Data sources: XDR Agent
Tags: Abnormal Communication Analytics, Malicious Packages Analytics

An npm package executed by Node.js or Bun initiated an outbound connection to an external host that is rarely contacted by that package within the organization. Such uncommon connections may indicate a supply-chain compromise (for example, a malicious postinstall script), command and control, data exfiltration, or other unexpected outbound activity.

## Goal

Abuse an npm package executed by Node.js or Bun (for example, via a malicious postinstall script) to establish command and control or exfiltrate data to a rarely seen external host.

## Response

Review the full command line used by the package. Check the reputation of the external destination host. Verify whether the npm package is legitimate and expected on the host.

## Variation 1: Uncommon communication from an npm package to an external host that is a blockchain infrastructure address

Name: Uncommon communication from an npm package to an external host that is a blockchain infrastructure address
Severity: Low
MITRE: Supply Chain Compromise: Compromise Software Dependencies and Development Tools (T1195.001), Application Layer Protocol (T1071), Web Service: Dead Drop Resolver (T1102.001)

## Variation 2: Uncommon communication from an npm package to an external host that is a messaging service API, using a command-line tool

Name: Uncommon communication from an npm package to an external host that is a messaging service API, using a command-line tool
Severity: Low

## Variation 3: Uncommon communication from an npm package to an external host via a tunneling service

Name: Uncommon communication from an npm package to an external host via a tunneling service
Severity: Low
MITRE: Supply Chain Compromise: Compromise Software Dependencies and Development Tools (T1195.001), Application Layer Protocol (T1071), Protocol Tunneling (T1572)

## Variation 4: Uncommon communication from an npm package to an external host that is a code-sharing website

Name: Uncommon communication from an npm package to an external host that is a code-sharing website
Severity: Low

## Variation 5: Uncommon communication from an npm package to an external host on a dynamic DNS domain

Name: Uncommon communication from an npm package to an external host on a dynamic DNS domain
Severity: Low

## Variation 6: Uncommon communication from an npm package to an external host on a rare or commonly abused top-level domain

Name: Uncommon communication from an npm package to an external host on a rare or commonly abused top-level domain
Severity: Low

## Variation 7: Uncommon communication from an npm package to an external host using a command-line network utility

Name: Uncommon communication from an npm package to an external host using a command-line network utility
Severity: Low

## Variation 8: Uncommon communication from an npm package to an external host where the domain is rare

Name: Uncommon communication from an npm package to an external host where the domain is rare
Severity: Low

## Variation 9: Uncommon communication from an npm package to an external host where the IP address is rare

Name: Uncommon communication from an npm package to an external host where the IP address is rare
Severity: Low
