# Uncommon macOS shell command execution

ID: analytics/uncommon-macos-shell-command-execution
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Shell Analytics

An unusual process execution of a shell command on macOS. This action may indicate possible exploitation or shell command execution via a backdoor.

## Goal

An attacker may attempt to execute a malicious shell command on the system.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Check the executed shell command (and possible child processes) for malicious actions.

## Variation 1: Uncommon macOS shell command execution by a BAS solution

Name: Uncommon macOS shell command execution by a BAS solution
Severity: High

## Variation 2: Uncommon macOS shell command execution running a curl / wget in an uncommon way, initiated by an AI agent

Name: Uncommon macOS shell command execution running a curl / wget in an uncommon way, initiated by an AI agent
Severity: High

## Variation 3: Uncommon macOS shell command execution running a curl / wget in an uncommon way

Name: Uncommon macOS shell command execution running a curl / wget in an uncommon way
Severity: High

## Variation 4: Uncommon macOS shell command execution taking a screenshot

Name: Uncommon macOS shell command execution taking a screenshot
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Screen Capture (T1113)
Tactics: Execution (TA0002), Collection (TA0009)

## Variation 5: Uncommon macOS shell command execution trying to gather information about the system

Name: Uncommon macOS shell command execution trying to gather information about the system
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), System Information Discovery (T1082), Software Discovery (T1518), Account Discovery (T1087), Account Discovery: Local Account (T1087.001), System Owner/User Discovery (T1033), Network Service Discovery (T1046), System Network Configuration Discovery (T1016), System Network Connections Discovery (T1049), File and Directory Discovery (T1083), Peripheral Device Discovery (T1120), Software Discovery: Security Software Discovery (T1518.001)
Tactics: Execution (TA0002), Discovery (TA0007)

## Variation 6: Uncommon macOS shell command execution loading a kernel extension

Name: Uncommon macOS shell command execution loading a kernel extension
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Boot or Logon Autostart Execution: Kernel Modules and Extensions (T1547.006)
Tactics: Execution (TA0002), Persistence (TA0003), Privilege Escalation (TA0004)

## Variation 7: Uncommon macOS shell command execution, possibly granting file execution permissions

Name: Uncommon macOS shell command execution, possibly granting file execution permissions
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), File and Directory Permissions Modification (T1222)
Tactics: Execution (TA0002), Defense Impairment (TA0112)

## Variation 8: Uncommon macOS shell command execution running a process kill command

Name: Uncommon macOS shell command execution running a process kill command
Severity: Low

## Variation 9: Uncommon macOS shell command execution executed an AppleScript

Name: Uncommon macOS shell command execution executed an AppleScript
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: AppleScript (T1059.002)

## Variation 10: Uncommon macOS shell command execution from an unsigned process

Name: Uncommon macOS shell command execution from an unsigned process
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Masquerading: Invalid Code Signature (T1036.001)
Tactics: Execution (TA0002), Stealth (TA0005)

## Variation 11: Uncommon macOS shell command execution of an exceedingly rare process

Name: Uncommon macOS shell command execution of an exceedingly rare process
Severity: Low
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Command and Scripting Interpreter (T1059), Network Service Discovery (T1046)
Tactics: Execution (TA0002), Discovery (TA0007)
