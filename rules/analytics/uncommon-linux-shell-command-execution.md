# Uncommon Linux shell command execution

ID: analytics/uncommon-linux-shell-command-execution
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Shell Analytics

An unusual process execution of a shell command on Linux. This action may indicate possible exploitation or shell command execution via a backdoor.

## Goal

An attacker may attempt to execute a malicious shell command on the system.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Check the executed shell command (and possible child processes) for malicious actions.

## Variation 1: Uncommon Linux shell command execution by a BAS solution

Name: Uncommon Linux shell command execution by a BAS solution
Severity: High

## Variation 2: Uncommon Linux shell command execution disabling firewall

Name: Uncommon Linux shell command execution disabling firewall
Severity: High
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Disable or Modify Tools (T1685)
Tactics: Execution (TA0002), Defense Impairment (TA0112)

## Variation 3: Uncommon Linux shell command execution, possibly running LinPEAS

Name: Uncommon Linux shell command execution, possibly running LinPEAS
Severity: High
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Exploitation for Privilege Escalation (T1068)
Tactics: Execution (TA0002), Privilege Escalation (TA0004)

## Variation 4: Uncommon Linux shell command execution using exploitation tool

Name: Uncommon Linux shell command execution using exploitation tool
Severity: High

## Variation 5: Uncommon Linux shell command execution taking a screenshot

Name: Uncommon Linux shell command execution taking a screenshot
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Screen Capture (T1113)
Tactics: Execution (TA0002), Collection (TA0009)

## Variation 6: Uncommon Linux shell command execution trying to gather information about the system

Name: Uncommon Linux shell command execution trying to gather information about the system
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), System Information Discovery (T1082), Software Discovery (T1518), Account Discovery (T1087), Account Discovery: Local Account (T1087.001), System Owner/User Discovery (T1033), Network Service Discovery (T1046), System Network Configuration Discovery (T1016), System Network Connections Discovery (T1049), File and Directory Discovery (T1083), Peripheral Device Discovery (T1120), Software Discovery: Security Software Discovery (T1518.001)
Tactics: Execution (TA0002), Discovery (TA0007)

## Variation 7: Uncommon Linux shell command execution loading a kernel module

Name: Uncommon Linux shell command execution loading a kernel module
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Boot or Logon Autostart Execution: Kernel Modules and Extensions (T1547.006)
Tactics: Execution (TA0002), Persistence (TA0003), Privilege Escalation (TA0004)

## Variation 8: Uncommon Linux shell command execution, possibly granting file execution permissions

Name: Uncommon Linux shell command execution, possibly granting file execution permissions
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), File and Directory Permissions Modification (T1222)
Tactics: Execution (TA0002), Defense Impairment (TA0112)

## Variation 9: Uncommon Linux shell command execution running a network tool

Name: Uncommon Linux shell command execution running a network tool
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Network Service Discovery (T1046)
Tactics: Execution (TA0002), Discovery (TA0007)

## Variation 10: Uncommon Linux shell command execution setting a scheduled task

Name: Uncommon Linux shell command execution setting a scheduled task
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Scheduled Task/Job (T1053)

## Variation 11: Uncommon Linux shell command execution running a process kill command

Name: Uncommon Linux shell command execution running a process kill command
Severity: Low

## Variation 12: Uncommon Linux shell command execution with su/sudo elevation

Name: Uncommon Linux shell command execution with su/sudo elevation

## Variation 13: Uncommon Linux shell command execution accessing history (e.g. bash history or login records)

Name: Uncommon Linux shell command execution accessing history (e.g. bash history or login records)
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Unsecured Credentials: Shell History (T1552.003)
Tactics: Execution (TA0002), Credential Access (TA0006)

## Variation 14: Uncommon Linux shell command execution from a scripting language interpreter

Name: Uncommon Linux shell command execution from a scripting language interpreter

## Variation 15: Uncommon Linux shell command execution executed from within a web server

Name: Uncommon Linux shell command execution executed from within a web server
