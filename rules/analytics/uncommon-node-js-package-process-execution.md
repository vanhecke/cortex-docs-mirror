# Uncommon Node.js package process execution
Sev: Informational
Tactic: Execution (TA0002); Initial Access (TA0001)
Tech: Command and Scripting Interpreter (T1059); Supply Chain Compromise: Compromise Software Supply Chain (T1195.002)
ReqData: XDR Agent
Tags: Malicious Packages Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-node-js-package-process-execution

## Description

An npm package run by Node.js or Bun launched a process with a process path and command line rarely seen for that package within the organization. Such abnormal execution can indicate a malicious package, supply-chain compromise (e.g. malicious postinstall scripts), or hands-on-keyboard activity.

## Attacker's goals

Abuse an npm package run by Node.js or Bun (e.g. via a malicious postinstall script) to run unexpected commands - reconnaissance, payload download/execution, or hands-on-keyboard activity.

## Investigative actions

Review the full command line launched by the package. Inspect the launched process and determine whether the execution is expected. Verify whether the npm package is legitimate and expected on the host.

## Variations (fields that differ from the rule above)

### Uncommon Node.js package process execution to access credential files
Sev: Low
Tactic: Initial Access (TA0001); Credential Access (TA0006)
Tech: Supply Chain Compromise: Compromise Software Supply Chain (T1195.002); Unsecured Credentials: Credentials In Files (T1552.001); Unsecured Credentials: Private Keys (T1552.004)

### Uncommon Node.js package process execution to download and run a payload
Sev: Low
Tactic: Execution (TA0002); Initial Access (TA0001); Command and Control (TA0011)
Tech: Command and Scripting Interpreter (T1059); Supply Chain Compromise: Compromise Software Supply Chain (T1195.002); Ingress Tool Transfer (T1105)

### Uncommon Node.js package process execution to start or persist a background service
Sev: Low
Tactic: Execution (TA0002); Initial Access (TA0001); Persistence (TA0003)
Tech: Supply Chain Compromise: Compromise Software Supply Chain (T1195.002); Create or Modify System Process (T1543); Scheduled Task/Job (T1053)

### Uncommon Node.js package process execution to harvest secrets or tokens
Sev: Low
Tactic: Initial Access (TA0001); Credential Access (TA0006)
Tech: Supply Chain Compromise: Compromise Software Supply Chain (T1195.002); Unsecured Credentials: Credentials In Files (T1552.001); Unsecured Credentials: Cloud Instance Metadata API (T1552.005)

### Uncommon Node.js package process execution using curl or wget
Sev: Low
Tactic: Execution (TA0002); Initial Access (TA0001); Command and Control (TA0011)
Tech: Command and Scripting Interpreter (T1059); Supply Chain Compromise: Compromise Software Supply Chain (T1195.002); Ingress Tool Transfer (T1105)

### Uncommon Node.js package process execution of a rare unsigned binary
Sev: Low
