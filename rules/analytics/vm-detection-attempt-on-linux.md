# VM Detection attempt on Linux

ID: analytics/vm-detection-attempt-on-linux
Severity: Informational
Type: analytics_bioc
MITRE: Virtualization/Sandbox Evasion: System Checks (T1497.001)
Tactics: Stealth (TA0005), Discovery (TA0007)
Data sources: XDR Agent

A Process executed a command and/or accessed a file that can be used to detect VM environments.

## Goal

Avoid malware analysis by identifying execution from within sandboxes and virtual machines.

## Response

Review the process for additional malicious actions. Check for any additional alerts raised within the same context of the script.

## Variation 1: VM Detection attempt on Linux with further reconnaissance commands

Name: VM Detection attempt on Linux with further reconnaissance commands
Severity: Medium
MITRE: Virtualization/Sandbox Evasion: System Checks (T1497.001), System Owner/User Discovery (T1033)
Tactics: Stealth (TA0005), Discovery (TA0007), Discovery (TA0007)

## Variation 2: VM Detection attempt on Linux using an unpopular technique

Name: VM Detection attempt on Linux using an unpopular technique
Severity: Low
