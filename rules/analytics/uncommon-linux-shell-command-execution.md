# Uncommon Linux shell command execution
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059)
ReqData: XDR Agent
Tags: Shell Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-linux-shell-command-execution

## Description

An unusual process execution of a shell command on Linux. This action may indicate possible exploitation or shell command execution via a backdoor.

## Attacker's goals

An attacker may attempt to execute a malicious shell command on the system.

## Investigative actions

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Check the executed shell command (and possible child processes) for malicious actions.

## Variations (fields that differ from the rule above)

### Uncommon Linux shell command execution by a BAS solution
Sev: High

### Uncommon Linux shell command execution disabling firewall
Sev: High
Tactic: Execution (TA0002); Defense Impairment (TA0112)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Disable or Modify Tools (T1685)

### Uncommon Linux shell command execution, possibly running LinPEAS
Sev: High
Tactic: Execution (TA0002); Privilege Escalation (TA0004)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Exploitation for Privilege Escalation (T1068)

### Uncommon Linux shell command execution using exploitation tool
Sev: High

### Uncommon Linux shell command execution taking a screenshot
Sev: Low
Tactic: Execution (TA0002); Collection (TA0009)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Screen Capture (T1113)

### Uncommon Linux shell command execution trying to gather information about the system
Sev: Low
Tactic: Execution (TA0002); Discovery (TA0007)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); System Information Discovery (T1082); Software Discovery (T1518); Account Discovery (T1087); Account Discovery: Local Account (T1087.001); System Owner/User Discovery (T1033); Network Service Discovery (T1046); System Network Configuration Discovery (T1016); System Network Connections Discovery (T1049); File and Directory Discovery (T1083); Peripheral Device Discovery (T1120); Software Discovery: Security Software Discovery (T1518.001)

### Uncommon Linux shell command execution loading a kernel module
Sev: Low
Tactic: Execution (TA0002); Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Boot or Logon Autostart Execution: Kernel Modules and Extensions (T1547.006)

### Uncommon Linux shell command execution, possibly granting file execution permissions
Sev: Low
Tactic: Execution (TA0002); Defense Impairment (TA0112)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); File and Directory Permissions Modification (T1222)

### Uncommon Linux shell command execution running a network tool
Sev: Low
Tactic: Execution (TA0002); Discovery (TA0007)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Network Service Discovery (T1046)

### Uncommon Linux shell command execution setting a scheduled task
Sev: Low
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Scheduled Task/Job (T1053)

### Uncommon Linux shell command execution running a process kill command
Sev: Low

### Uncommon Linux shell command execution with su/sudo elevation

### Uncommon Linux shell command execution accessing history (e.g. bash history or login records)
Tactic: Execution (TA0002); Credential Access (TA0006)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Unsecured Credentials: Shell History (T1552.003)

### Uncommon Linux shell command execution from a scripting language interpreter

### Uncommon Linux shell command execution executed from within a web server
