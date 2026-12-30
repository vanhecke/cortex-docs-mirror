# Uncommon macOS process communication to a rare external host

ID: analytics/uncommon-macos-process-communication-to-a-rare-external-host
Severity: Informational
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: Abnormal Communication Analytics

An uncommon process is connecting to an external host that is rarely accessed within the organization. This connection pattern is consistent with malicious activity such as command and control execution, malware download and so on.

## Goal

Establish a remote backdoor to issue instructions, deploy additional payloads, and maintain long-term persistence across the infected fleet.

## Response

Identify the process contacting the remote host and determine whether the traffic is malicious. Look for other endpoints on your network that are also contacting the suspicious host. Inspect the host or URL for suspicious indicators or its presence in malicious reputation lists.

## Variation 1: Uncommon macOS process communication to a rare external host initiated by an AppleScript interpreter

Name: Uncommon macOS process communication to a rare external host initiated by an AppleScript interpreter
Severity: High
MITRE: Application Layer Protocol (T1071), Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: AppleScript (T1059.002), User Execution (T1204), User Execution: Malicious Copy and Paste (T1204.004)
Tactics: Command and Control (TA0011), Execution (TA0002)

## Variation 2: Uncommon macOS process communication to a rare external host while retrieving a hash-named staged payload

Name: Uncommon macOS process communication to a rare external host while retrieving a hash-named staged payload
Severity: High
MITRE: Application Layer Protocol (T1071), Ingress Tool Transfer (T1105), User Execution (T1204), User Execution: Malicious Copy and Paste (T1204.004)
Tactics: Command and Control (TA0011), Execution (TA0002)

## Variation 3: Uncommon macOS process communication to a rare external host by security testing tool

Name: Uncommon macOS process communication to a rare external host by security testing tool
Severity: High

## Variation 4: Uncommon macOS process communication to a rare external host with a frequently abused TLD

Name: Uncommon macOS process communication to a rare external host with a frequently abused TLD
Severity: Medium
MITRE: Application Layer Protocol (T1071), Masquerading (T1036)
Tactics: Command and Control (TA0011), Stealth (TA0005)

## Variation 5: Uncommon macOS process communication to a rare external host while using a CLI utility to establish a connection with a messaging service API

Name: Uncommon macOS process communication to a rare external host while using a CLI utility to establish a connection with a messaging service API
Severity: Medium
MITRE: Application Layer Protocol (T1071), Exfiltration Over C2 Channel (T1041), Exfiltration Over Web Service (T1567), Command and Scripting Interpreter (T1059)
Tactics: Command and Control (TA0011), Exfiltration (TA0010), Execution (TA0002)

## Variation 6: Uncommon macOS process communication to a rare external host involving a code sharing website by a high-risk actor

Name: Uncommon macOS process communication to a rare external host involving a code sharing website by a high-risk actor
Severity: Medium
MITRE: Application Layer Protocol (T1071), Web Service (T1102)

## Variation 7: Uncommon macOS process communication to a rare external host involving a code sharing website

Name: Uncommon macOS process communication to a rare external host involving a code sharing website
Severity: Low
MITRE: Application Layer Protocol (T1071), Web Service (T1102)

## Variation 8: Uncommon macOS process communication to a rare external host related to LOTTunnels

Name: Uncommon macOS process communication to a rare external host related to LOTTunnels
Severity: Low
MITRE: Application Layer Protocol (T1071), Protocol Tunneling (T1572), Exfiltration Over Alternative Protocol (T1048), Obfuscated Files or Information (T1027)
Tactics: Exfiltration (TA0010), Stealth (TA0005), Command and Control (TA0011)

## Variation 9: Uncommon macOS process communication to a rare external host with a rare TLD

Name: Uncommon macOS process communication to a rare external host with a rare TLD
Severity: Low
MITRE: Application Layer Protocol (T1071), Masquerading (T1036)
Tactics: Command and Control (TA0011), Stealth (TA0005)

## Variation 10: Uncommon macOS process communication to a rare external host while using a CLI utility and piping to script

Name: Uncommon macOS process communication to a rare external host while using a CLI utility and piping to script
Severity: Low
MITRE: Application Layer Protocol (T1071), Exfiltration Over C2 Channel (T1041), Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Unix Shell (T1059.004)
Tactics: Command and Control (TA0011), Exfiltration (TA0010), Execution (TA0002)

## Variation 11: Uncommon macOS process communication to a rare external host while using a CLI utility to download and change permission

Name: Uncommon macOS process communication to a rare external host while using a CLI utility to download and change permission
Severity: Low
MITRE: Application Layer Protocol (T1071), Exfiltration Over C2 Channel (T1041), Command and Scripting Interpreter (T1059), File and Directory Permissions Modification (T1222), File and Directory Permissions Modification: Linux and Mac Permissions (T1222.002), Ingress Tool Transfer (T1105)
Tactics: Exfiltration (TA0010), Execution (TA0002), Defense Impairment (TA0112), Command and Control (TA0011)

## Variation 12: Uncommon macOS process communication to a rare external host while using a CLI utility running by an unsigned process

Name: Uncommon macOS process communication to a rare external host while using a CLI utility running by an unsigned process
Severity: Low
MITRE: Application Layer Protocol (T1071), Exfiltration Over C2 Channel (T1041), Subvert Trust Controls (T1553), Masquerading (T1036)
Tactics: Command and Control (TA0011), Exfiltration (TA0010), Stealth (TA0005), Defense Impairment (TA0112)

## Variation 13: Uncommon macOS process communication to a rare external host while using a CLI utility and saving data to a temporary folder

Name: Uncommon macOS process communication to a rare external host while using a CLI utility and saving data to a temporary folder
Severity: Low
MITRE: Application Layer Protocol (T1071), Exfiltration Over C2 Channel (T1041), Data Staged (T1074), Data Staged: Local Data Staging (T1074.001), Hide Artifacts (T1564), Indicator Removal (T1070)
Tactics: Command and Control (TA0011), Exfiltration (TA0010), Stealth (TA0005), Collection (TA0009)

## Variation 14: Uncommon macOS process communication to a rare external host while using a CLI utility and downloading a script

Name: Uncommon macOS process communication to a rare external host while using a CLI utility and downloading a script
Severity: Low
MITRE: Application Layer Protocol (T1071), Exfiltration Over C2 Channel (T1041), Ingress Tool Transfer (T1105), Command and Scripting Interpreter (T1059)
Tactics: Exfiltration (TA0010), Execution (TA0002), Command and Control (TA0011)

## Variation 15: Uncommon macOS process communication to a rare external host while using a CLI utility

Name: Uncommon macOS process communication to a rare external host while using a CLI utility
Severity: Low
MITRE: Application Layer Protocol (T1071), Exfiltration Over C2 Channel (T1041), Command and Scripting Interpreter (T1059)
Tactics: Command and Control (TA0011), Exfiltration (TA0010), Execution (TA0002)
