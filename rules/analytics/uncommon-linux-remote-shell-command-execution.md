# Uncommon Linux remote shell command execution
Sev: Informational
Tactic: Execution (TA0002); Lateral Movement (TA0008)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Remote Services (T1021)
ReqData: XDR Agent
Tags: Shell Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-linux-remote-shell-command-execution

## Description

An unusual process execution of a shell command on Linux from a remote source. This action may indicate possible exploitation or shell command execution via a backdoor.

## Attacker's goals

An attacker may attempt to execute a malicious shell command on the system.

## Investigative actions

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Check the executed shell command (and possible child processes) for malicious actions.

## Variations (fields that differ from the rule above)

### Uncommon Linux remote shell command execution, possibly running LinPEAS
Sev: High
Tactic: Execution (TA0002); Lateral Movement (TA0008); Privilege Escalation (TA0004)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Remote Services (T1021); Exploitation for Privilege Escalation (T1068)

### Uncommon Linux remote shell command execution using an exploitation tool
Sev: High
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Remote Services (T1021); Exploitation of Remote Services (T1210)

### Uncommon Linux remote shell command execution executing a reverse interactive shell
Sev: Medium

### Uncommon Linux remote shell command execution downloading a shell script
Sev: Medium

### Uncommon Linux remote shell command execution disabling firewall
Sev: Low
Tactic: Execution (TA0002); Lateral Movement (TA0008); Defense Impairment (TA0112)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Remote Services (T1021); Disable or Modify Tools (T1685)

### Uncommon Linux remote shell command execution taking a screenshot
Sev: Low
Tactic: Execution (TA0002); Lateral Movement (TA0008); Collection (TA0009)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Remote Services (T1021); Screen Capture (T1113)

### Uncommon Linux remote shell command execution possibly running from an XZ backdoor
Sev: Low

### Uncommon Linux remote shell command execution running as root
Sev: Low

### Uncommon Linux remote shell command execution setting a scheduled task
Sev: Low
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Remote Services (T1021); Scheduled Task/Job (T1053)

### Uncommon Linux remote shell command execution running a process kill command
Sev: Low

### Uncommon Linux remote shell command execution loading a kernel module
Tactic: Execution (TA0002); Lateral Movement (TA0008); Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Remote Services (T1021); Boot or Logon Autostart Execution: Kernel Modules and Extensions (T1547.006)

### Uncommon Linux remote shell command execution via non-SSH or SSH on a non-standard port
Tactic: Execution (TA0002); Lateral Movement (TA0008); Command and Control (TA0011)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Remote Services (T1021); Non-Standard Port (T1571)

### Uncommon Linux remote shell command execution running a network tool
Tactic: Execution (TA0002); Lateral Movement (TA0008); Discovery (TA0007)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Remote Services (T1021); Network Service Discovery (T1046)

### Uncommon Linux remote shell command execution trying to gather information about the system
Tactic: Execution (TA0002); Lateral Movement (TA0008); Discovery (TA0007)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Remote Services (T1021); System Information Discovery (T1082); Software Discovery (T1518); Account Discovery (T1087); Account Discovery: Local Account (T1087.001); System Owner/User Discovery (T1033); Network Service Discovery (T1046); System Network Configuration Discovery (T1016); System Network Connections Discovery (T1049); File and Directory Discovery (T1083); Peripheral Device Discovery (T1120); Software Discovery: Security Software Discovery (T1518.001)

### Uncommon Linux remote shell command execution, possibly granting file execution permissions
Tactic: Execution (TA0002); Lateral Movement (TA0008); Defense Impairment (TA0112)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Command and Scripting Interpreter (T1059); Remote Services (T1021); File and Directory Permissions Modification (T1222)
