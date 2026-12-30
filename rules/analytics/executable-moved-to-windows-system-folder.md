# Executable moved to Windows system folder

ID: analytics/executable-moved-to-windows-system-folder
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading (T1036)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: EDR Windows Disguised Processes

An attacker may be trying to avoid detection by moving an executable to a Windows system folder.

## Goal

An attacker may be trying to avoid detection by moving an executable to a Windows system folder.

## Response

Check if the file is known in organization or malicious. Check if the digital signature of the file is valid and belongs to a known good software vendor. Investigate the process that has moved the file to the system folder.

## Variation 1: Rare executable moved to Windows system folder by rare causality actor

Name: Rare executable moved to Windows system folder by rare causality actor
Severity: Medium

## Variation 2: Executable moved to Windows system folder by remote causality and a rare actor

Name: Executable moved to Windows system folder by remote causality and a rare actor
Severity: Medium

## Variation 3: Rare executable moved to Windows system folder by rare actor

Name: Rare executable moved to Windows system folder by rare actor
Severity: Low

## Variation 4: Executable moved to Windows system folder by rare and unsigned actor

Name: Executable moved to Windows system folder by rare and unsigned actor
Severity: Low
