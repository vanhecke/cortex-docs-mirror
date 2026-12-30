# Image file execution options (IFEO) registry key set

ID: analytics/image-file-execution-options-ifeo-registry-key-set
Severity: Low
Type: analytics_bioc
MITRE: Event Triggered Execution: Image File Execution Options Injection (T1546.012)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Attackers may use the Image File Execution Options Registry key to launch their executable whenever the user attempts to execute a certain executable.

## Goal

Adversaries may establish persistence and/or elevate privileges by executing malicious content triggered by Image File Execution Options debuggers.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Look at the debugged process and what it is executing to determine if it is malicious.

## Variation 1: Image file execution options (IFEO) registry key set to execute a shell or scripting engine process

Name: Image file execution options (IFEO) registry key set to execute a shell or scripting engine process
Severity: High

## Variation 2: Image file execution options (IFEO) registry key set to activate Windows licenses illegally

Name: Image file execution options (IFEO) registry key set to activate Windows licenses illegally
Severity: Medium
Description: Attackers may use the Image File Execution Options Registry key to launch their executable whenever the user attempts to execute a certain executable. This is also used by tools that were made to activate Windows licenses illegally.

## Variation 3: Image file execution options (IFEO) registry key set using reg.exe

Name: Image file execution options (IFEO) registry key set using reg.exe
Severity: High
