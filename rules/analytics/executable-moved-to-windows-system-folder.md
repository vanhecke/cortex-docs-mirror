# Executable moved to Windows system folder
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Masquerading (T1036)
ReqData: XDR Agent
Tags: EDR Windows Disguised Processes
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/executable-moved-to-windows-system-folder

## Description

An attacker may be trying to avoid detection by moving an executable to a Windows system folder.

## Attacker's goals

An attacker may be trying to avoid detection by moving an executable to a Windows system folder.

## Investigative actions

Check if the file is known in organization or malicious. Check if the digital signature of the file is valid and belongs to a known good software vendor. Investigate the process that has moved the file to the system folder.

## Variations (fields that differ from the rule above)

### Rare executable moved to Windows system folder by rare causality actor
Sev: Medium

### Executable moved to Windows system folder by remote causality and a rare actor
Sev: Medium

### Rare executable moved to Windows system folder by rare actor
Sev: Low

### Executable moved to Windows system folder by rare and unsigned actor
Sev: Low
