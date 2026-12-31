# Security tools detection attempt
Sev: Informational
Tactic: Stealth (TA0005); Discovery (TA0007)
Tech: Virtualization/Sandbox Evasion (T1497); Virtualization/Sandbox Evasion: System Checks (T1497.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/security-tools-detection-attempt

## Description

A script has executed commands that can be used to detect security tools.

## Attacker's goals

Avoid detection by identifying execution alongside security tools that may alert on a malicious script.

## Investigative actions

Review the script for additional malicious actions. Check for any additional alerts raised within the same context of the script.
