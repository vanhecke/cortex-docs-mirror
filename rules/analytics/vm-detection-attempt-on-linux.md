# VM Detection attempt on Linux
Sev: Informational
Tactic: Stealth (TA0005); Discovery (TA0007)
Tech: Virtualization/Sandbox Evasion: System Checks (T1497.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/vm-detection-attempt-on-linux

## Description

A Process executed a command and/or accessed a file that can be used to detect VM environments.

## Attacker's goals

Avoid malware analysis by identifying execution from within sandboxes and virtual machines.

## Investigative actions

Review the process for additional malicious actions. Check for any additional alerts raised within the same context of the script.

## Variations (fields that differ from the rule above)

### VM Detection attempt on Linux with further reconnaissance commands
Sev: Medium
Tactic: Stealth (TA0005); Discovery (TA0007); Discovery (TA0007)
Tech: Virtualization/Sandbox Evasion: System Checks (T1497.001); System Owner/User Discovery (T1033)

### VM Detection attempt on Linux using an unpopular technique
Sev: Low
