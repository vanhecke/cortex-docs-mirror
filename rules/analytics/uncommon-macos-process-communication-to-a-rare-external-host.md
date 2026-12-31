# Uncommon macOS process communication to a rare external host
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071)
ReqData: XDR Agent
Tags: Abnormal Communication Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-macos-process-communication-to-a-rare-external-host

## Description

An uncommon process is connecting to an external host that is rarely accessed within the organization. This connection pattern is consistent with malicious activity such as command and control execution, malware download and so on.

## Attacker's goals

Establish a remote backdoor to issue instructions, deploy additional payloads, and maintain long-term persistence across the infected fleet.

## Investigative actions

Identify the process contacting the remote host and determine whether the traffic is malicious. Look for other endpoints on your network that are also contacting the suspicious host. Inspect the host or URL for suspicious indicators or its presence in malicious reputation lists.

## Variations (fields that differ from the rule above)

### Uncommon macOS process communication to a rare external host initiated by an AppleScript interpreter
Sev: High
Tactic: Command and Control (TA0011); Execution (TA0002)
Tech: Application Layer Protocol (T1071); Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: AppleScript (T1059.002); User Execution (T1204); User Execution: Malicious Copy and Paste (T1204.004)

### Uncommon macOS process communication to a rare external host while retrieving a hash-named staged payload
Sev: High
Tactic: Command and Control (TA0011); Execution (TA0002)
Tech: Application Layer Protocol (T1071); Ingress Tool Transfer (T1105); User Execution (T1204); User Execution: Malicious Copy and Paste (T1204.004)

### Uncommon macOS process communication to a rare external host by security testing tool
Sev: High

### Uncommon macOS process communication to a rare external host with a frequently abused TLD
Sev: Medium
Tactic: Command and Control (TA0011); Stealth (TA0005)
Tech: Application Layer Protocol (T1071); Masquerading (T1036)

### Uncommon macOS process communication to a rare external host while using a CLI utility to establish a connection with a messaging service API
Sev: Medium
Tactic: Command and Control (TA0011); Exfiltration (TA0010); Execution (TA0002)
Tech: Application Layer Protocol (T1071); Exfiltration Over C2 Channel (T1041); Exfiltration Over Web Service (T1567); Command and Scripting Interpreter (T1059)

### Uncommon macOS process communication to a rare external host involving a code sharing website by a high-risk actor
Sev: Medium
Tech: Application Layer Protocol (T1071); Web Service (T1102)

### Uncommon macOS process communication to a rare external host involving a code sharing website
Sev: Low
Tech: Application Layer Protocol (T1071); Web Service (T1102)

### Uncommon macOS process communication to a rare external host related to LOTTunnels
Sev: Low
Tactic: Exfiltration (TA0010); Stealth (TA0005); Command and Control (TA0011)
Tech: Application Layer Protocol (T1071); Protocol Tunneling (T1572); Exfiltration Over Alternative Protocol (T1048); Obfuscated Files or Information (T1027)

### Uncommon macOS process communication to a rare external host with a rare TLD
Sev: Low
Tactic: Command and Control (TA0011); Stealth (TA0005)
Tech: Application Layer Protocol (T1071); Masquerading (T1036)

### Uncommon macOS process communication to a rare external host while using a CLI utility and piping to script
Sev: Low
Tactic: Command and Control (TA0011); Exfiltration (TA0010); Execution (TA0002)
Tech: Application Layer Protocol (T1071); Exfiltration Over C2 Channel (T1041); Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Unix Shell (T1059.004)

### Uncommon macOS process communication to a rare external host while using a CLI utility to download and change permission
Sev: Low
Tactic: Exfiltration (TA0010); Execution (TA0002); Defense Impairment (TA0112); Command and Control (TA0011)
Tech: Application Layer Protocol (T1071); Exfiltration Over C2 Channel (T1041); Command and Scripting Interpreter (T1059); File and Directory Permissions Modification (T1222); File and Directory Permissions Modification: Linux and Mac Permissions (T1222.002); Ingress Tool Transfer (T1105)

### Uncommon macOS process communication to a rare external host while using a CLI utility running by an unsigned process
Sev: Low
Tactic: Command and Control (TA0011); Exfiltration (TA0010); Stealth (TA0005); Defense Impairment (TA0112)
Tech: Application Layer Protocol (T1071); Exfiltration Over C2 Channel (T1041); Subvert Trust Controls (T1553); Masquerading (T1036)

### Uncommon macOS process communication to a rare external host while using a CLI utility and saving data to a temporary folder
Sev: Low
Tactic: Command and Control (TA0011); Exfiltration (TA0010); Stealth (TA0005); Collection (TA0009)
Tech: Application Layer Protocol (T1071); Exfiltration Over C2 Channel (T1041); Data Staged (T1074); Data Staged: Local Data Staging (T1074.001); Hide Artifacts (T1564); Indicator Removal (T1070)

### Uncommon macOS process communication to a rare external host while using a CLI utility and downloading a script
Sev: Low
Tactic: Exfiltration (TA0010); Execution (TA0002); Command and Control (TA0011)
Tech: Application Layer Protocol (T1071); Exfiltration Over C2 Channel (T1041); Ingress Tool Transfer (T1105); Command and Scripting Interpreter (T1059)

### Uncommon macOS process communication to a rare external host while using a CLI utility
Sev: Low
Tactic: Command and Control (TA0011); Exfiltration (TA0010); Execution (TA0002)
Tech: Application Layer Protocol (T1071); Exfiltration Over C2 Channel (T1041); Command and Scripting Interpreter (T1059)
