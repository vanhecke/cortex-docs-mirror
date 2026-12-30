# Uncommon Linux remote shell command execution

ID: analytics/uncommon-linux-remote-shell-command-execution
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Remote Services (T1021)
Tactics: Execution (TA0002), Lateral Movement (TA0008)
Data sources: XDR Agent
Tags: Shell Analytics

An unusual process execution of a shell command on Linux from a remote source. This action may indicate possible exploitation or shell command execution via a backdoor.

## Goal

An attacker may attempt to execute a malicious shell command on the system.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Check the executed shell command (and possible child processes) for malicious actions.

## Variation 1: Uncommon Linux remote shell command execution, possibly running LinPEAS

Name: Uncommon Linux remote shell command execution, possibly running LinPEAS
Severity: High
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Remote Services (T1021), Exploitation for Privilege Escalation (T1068)
Tactics: Execution (TA0002), Lateral Movement (TA0008), Privilege Escalation (TA0004)

## Variation 2: Uncommon Linux remote shell command execution using an exploitation tool

Name: Uncommon Linux remote shell command execution using an exploitation tool
Severity: High
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Remote Services (T1021), Exploitation of Remote Services (T1210)

## Variation 3: Uncommon Linux remote shell command execution executing a reverse interactive shell

Name: Uncommon Linux remote shell command execution executing a reverse interactive shell
Severity: Medium

## Variation 4: Uncommon Linux remote shell command execution downloading a shell script

Name: Uncommon Linux remote shell command execution downloading a shell script
Severity: Medium

## Variation 5: Uncommon Linux remote shell command execution disabling firewall

Name: Uncommon Linux remote shell command execution disabling firewall
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Remote Services (T1021), Disable or Modify Tools (T1685)
Tactics: Execution (TA0002), Lateral Movement (TA0008), Defense Impairment (TA0112)

## Variation 6: Uncommon Linux remote shell command execution taking a screenshot

Name: Uncommon Linux remote shell command execution taking a screenshot
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Remote Services (T1021), Screen Capture (T1113)
Tactics: Execution (TA0002), Lateral Movement (TA0008), Collection (TA0009)

## Variation 7: Uncommon Linux remote shell command execution possibly running from an XZ backdoor

Name: Uncommon Linux remote shell command execution possibly running from an XZ backdoor
Severity: Low

## Variation 8: Uncommon Linux remote shell command execution running as root

Name: Uncommon Linux remote shell command execution running as root
Severity: Low

## Variation 9: Uncommon Linux remote shell command execution setting a scheduled task

Name: Uncommon Linux remote shell command execution setting a scheduled task
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Remote Services (T1021), Scheduled Task/Job (T1053)

## Variation 10: Uncommon Linux remote shell command execution running a process kill command

Name: Uncommon Linux remote shell command execution running a process kill command
Severity: Low

## Variation 11: Uncommon Linux remote shell command execution loading a kernel module

Name: Uncommon Linux remote shell command execution loading a kernel module
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Remote Services (T1021), Boot or Logon Autostart Execution: Kernel Modules and Extensions (T1547.006)
Tactics: Execution (TA0002), Lateral Movement (TA0008), Persistence (TA0003), Privilege Escalation (TA0004)

## Variation 12: Uncommon Linux remote shell command execution via non-SSH or SSH on a non-standard port

Name: Uncommon Linux remote shell command execution via non-SSH or SSH on a non-standard port
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Remote Services (T1021), Non-Standard Port (T1571)
Tactics: Execution (TA0002), Lateral Movement (TA0008), Command and Control (TA0011)

## Variation 13: Uncommon Linux remote shell command execution running a network tool

Name: Uncommon Linux remote shell command execution running a network tool
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Remote Services (T1021), Network Service Discovery (T1046)
Tactics: Execution (TA0002), Lateral Movement (TA0008), Discovery (TA0007)

## Variation 14: Uncommon Linux remote shell command execution trying to gather information about the system

Name: Uncommon Linux remote shell command execution trying to gather information about the system
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Remote Services (T1021), System Information Discovery (T1082), Software Discovery (T1518), Account Discovery (T1087), Account Discovery: Local Account (T1087.001), System Owner/User Discovery (T1033), Network Service Discovery (T1046), System Network Configuration Discovery (T1016), System Network Connections Discovery (T1049), File and Directory Discovery (T1083), Peripheral Device Discovery (T1120), Software Discovery: Security Software Discovery (T1518.001)
Tactics: Execution (TA0002), Lateral Movement (TA0008), Discovery (TA0007)

## Variation 15: Uncommon Linux remote shell command execution, possibly granting file execution permissions

Name: Uncommon Linux remote shell command execution, possibly granting file execution permissions
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Remote Services (T1021), File and Directory Permissions Modification (T1222)
Tactics: Execution (TA0002), Lateral Movement (TA0008), Defense Impairment (TA0112)
