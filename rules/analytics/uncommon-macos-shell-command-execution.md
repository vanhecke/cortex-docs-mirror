# Uncommon macOS shell command execution
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059)
ReqData: XDR Agent
Tags: Shell Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-macos-shell-command-execution

## Description

An unusual process execution of a shell command on macOS. This action may indicate possible exploitation or shell command execution via a backdoor.

## Attacker's goals

An attacker may attempt to execute a malicious shell command on the system.

## Investigative actions

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Check the executed shell command (and possible child processes) for malicious actions.

## Variations (fields that differ from the rule above)

### Uncommon macOS shell command execution by a BAS solution
Sev: High

### Uncommon macOS shell command execution running a curl / wget in an uncommon way, initiated by an AI agent
Sev: High

### Uncommon macOS shell command execution running a curl / wget in an uncommon way
Sev: High

### Uncommon macOS shell command execution taking a screenshot
Sev: Low
Tactic: Execution (TA0002); Collection (TA0009)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Screen Capture (T1113)

### Uncommon macOS shell command execution trying to gather information about the system
Sev: Low
Tactic: Execution (TA0002); Discovery (TA0007)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); System Information Discovery (T1082); Software Discovery (T1518); Account Discovery (T1087); Account Discovery: Local Account (T1087.001); System Owner/User Discovery (T1033); Network Service Discovery (T1046); System Network Configuration Discovery (T1016); System Network Connections Discovery (T1049); File and Directory Discovery (T1083); Peripheral Device Discovery (T1120); Software Discovery: Security Software Discovery (T1518.001)

### Uncommon macOS shell command execution loading a kernel extension
Sev: Low
Tactic: Execution (TA0002); Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Boot or Logon Autostart Execution: Kernel Modules and Extensions (T1547.006)

### Uncommon macOS shell command execution, possibly granting file execution permissions
Sev: Low
Tactic: Execution (TA0002); Defense Impairment (TA0112)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); File and Directory Permissions Modification (T1222)

### Uncommon macOS shell command execution running a process kill command
Sev: Low

### Uncommon macOS shell command execution executed an AppleScript
Sev: Low
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: AppleScript (T1059.002)

### Uncommon macOS shell command execution from an unsigned process
Sev: Low
Tactic: Execution (TA0002); Stealth (TA0005)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Masquerading: Invalid Code Signature (T1036.001)

### Uncommon macOS shell command execution of an exceedingly rare process
Sev: Low
Tactic: Execution (TA0002); Discovery (TA0007)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Network Service Discovery (T1046)
