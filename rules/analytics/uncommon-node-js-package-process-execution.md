# Uncommon Node.js package process execution

ID: analytics/uncommon-node-js-package-process-execution
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter (T1059), Supply Chain Compromise: Compromise Software Supply Chain (T1195.002)
Tactics: Execution (TA0002), Initial Access (TA0001)
Data sources: XDR Agent
Tags: Malicious Packages Analytics

An npm package run by Node.js or Bun launched a process with a process path and command line rarely seen for that package within the organization. Such abnormal execution can indicate a malicious package, supply-chain compromise (e.g. malicious postinstall scripts), or hands-on-keyboard activity.

## Goal

Abuse an npm package run by Node.js or Bun (e.g. via a malicious postinstall script) to run unexpected commands - reconnaissance, payload download/execution, or hands-on-keyboard activity.

## Response

Review the full command line launched by the package. Inspect the launched process and determine whether the execution is expected. Verify whether the npm package is legitimate and expected on the host.

## Variation 1: Uncommon Node.js package process execution to access credential files

Name: Uncommon Node.js package process execution to access credential files
Severity: Low
MITRE: Supply Chain Compromise: Compromise Software Supply Chain (T1195.002), Unsecured Credentials: Credentials In Files (T1552.001), Unsecured Credentials: Private Keys (T1552.004)
Tactics: Initial Access (TA0001), Credential Access (TA0006)

## Variation 2: Uncommon Node.js package process execution to download and run a payload

Name: Uncommon Node.js package process execution to download and run a payload
Severity: Low
MITRE: Command and Scripting Interpreter (T1059), Supply Chain Compromise: Compromise Software Supply Chain (T1195.002), Ingress Tool Transfer (T1105)
Tactics: Execution (TA0002), Initial Access (TA0001), Command and Control (TA0011)

## Variation 3: Uncommon Node.js package process execution to start or persist a background service

Name: Uncommon Node.js package process execution to start or persist a background service
Severity: Low
MITRE: Supply Chain Compromise: Compromise Software Supply Chain (T1195.002), Create or Modify System Process (T1543), Scheduled Task/Job (T1053)
Tactics: Execution (TA0002), Initial Access (TA0001), Persistence (TA0003)

## Variation 4: Uncommon Node.js package process execution to harvest secrets or tokens

Name: Uncommon Node.js package process execution to harvest secrets or tokens
Severity: Low
MITRE: Supply Chain Compromise: Compromise Software Supply Chain (T1195.002), Unsecured Credentials: Credentials In Files (T1552.001), Unsecured Credentials: Cloud Instance Metadata API (T1552.005)
Tactics: Initial Access (TA0001), Credential Access (TA0006)

## Variation 5: Uncommon Node.js package process execution using curl or wget

Name: Uncommon Node.js package process execution using curl or wget
Severity: Low
MITRE: Command and Scripting Interpreter (T1059), Supply Chain Compromise: Compromise Software Supply Chain (T1195.002), Ingress Tool Transfer (T1105)
Tactics: Execution (TA0002), Initial Access (TA0001), Command and Control (TA0011)

## Variation 6: Uncommon Node.js package process execution of a rare unsigned binary

Name: Uncommon Node.js package process execution of a rare unsigned binary
Severity: Low
