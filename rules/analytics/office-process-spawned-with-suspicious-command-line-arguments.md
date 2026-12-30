# Office process spawned with suspicious command-line arguments

ID: analytics/office-process-spawned-with-suspicious-command-line-arguments
Severity: Low
Type: analytics_bioc
MITRE: Process Injection: Process Hollowing (T1055.012)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

An Office process was executed with LOLBIN-like command-line arguments. This behavior is exhibited in the VBA-RunPE tool that executes executables from the memory of Word/Excel/PowerPoint.

## Goal

Execute arbitrary code or run malicious applications undetected.

## Response

Check the file that spawns the office application and search for macros, formulas, or scripts.

## Variation 1: Masqueraded office process spawned with suspicious command-line arguments

Name: Masqueraded office process spawned with suspicious command-line arguments
Severity: Medium
Description: An executable masquerading an office process was executed with LOLBIN-like command-line arguments.
MITRE: Process Injection: Process Hollowing (T1055.012), Masquerading (T1036)

## Variation 2: PowerPoint process accesses a suspicious PPAM file

Name: PowerPoint process accesses a suspicious PPAM file
Description: A PowerPoint process opened a PPAM file which might be used to execute malicious code.
