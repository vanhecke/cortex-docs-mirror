# Uncommon communication from an npm package to an external host
Sev: Informational
Tactic: Initial Access (TA0001); Command and Control (TA0011)
Tech: Supply Chain Compromise: Compromise Software Dependencies and Development Tools (T1195.001); Application Layer Protocol (T1071)
ReqData: XDR Agent
Tags: Abnormal Communication Analytics, Malicious Packages Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-communication-from-an-npm-package-to-an-external-host

## Description

An npm package executed by Node.js or Bun initiated an outbound connection to an external host that is rarely contacted by that package within the organization. Such uncommon connections may indicate a supply-chain compromise (for example, a malicious postinstall script), command and control, data exfiltration, or other unexpected outbound activity.

## Attacker's goals

Abuse an npm package executed by Node.js or Bun (for example, via a malicious postinstall script) to establish command and control or exfiltrate data to a rarely seen external host.

## Investigative actions

Review the full command line used by the package. Check the reputation of the external destination host. Verify whether the npm package is legitimate and expected on the host.

## Variations (fields that differ from the rule above)

### Uncommon communication from an npm package to an external host that is a blockchain infrastructure address
Sev: Low
Tech: Supply Chain Compromise: Compromise Software Dependencies and Development Tools (T1195.001); Application Layer Protocol (T1071); Web Service: Dead Drop Resolver (T1102.001)

### Uncommon communication from an npm package to an external host that is a messaging service API, using a command-line tool
Sev: Low

### Uncommon communication from an npm package to an external host via a tunneling service
Sev: Low
Tech: Supply Chain Compromise: Compromise Software Dependencies and Development Tools (T1195.001); Application Layer Protocol (T1071); Protocol Tunneling (T1572)

### Uncommon communication from an npm package to an external host that is a code-sharing website
Sev: Low

### Uncommon communication from an npm package to an external host on a dynamic DNS domain
Sev: Low

### Uncommon communication from an npm package to an external host on a rare or commonly abused top-level domain
Sev: Low

### Uncommon communication from an npm package to an external host using a command-line network utility
Sev: Low

### Uncommon communication from an npm package to an external host where the domain is rare
Sev: Low

### Uncommon communication from an npm package to an external host where the IP address is rare
Sev: Low
