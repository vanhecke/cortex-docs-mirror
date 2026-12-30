# Fodhelper.exe UAC bypass

ID: analytics/fodhelper-exe-uac-bypass
Severity: Medium
Type: analytics_bioc
MITRE: Abuse Elevation Control Mechanism: Bypass User Account Control (T1548.002)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent

Attackers may use Fodhelper.exe to bypass UAC (User Account Control) by having it spawn their malicious process.

## Goal

Gain higher privileges by bypassing the User Account Control (UAC).

## Response

Search for a registry event that changes the key Software\Classes\ms-settings. Review the process that made the registry key. Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
