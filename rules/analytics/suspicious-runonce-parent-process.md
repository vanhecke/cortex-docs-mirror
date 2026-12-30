# Suspicious RunOnce Parent Process

ID: analytics/suspicious-runonce-parent-process
Severity: Low
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder (T1547.001)
Tactics: Persistence (TA0003)
Data sources: XDR Agent

Runonce.exe executes commands under the Registry key HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce, typically on computer boot and user login events.

## Goal

An attacker is trying to perform an action on the system at a later point, achieving persistence.

## Response

Investigate the endpoint to determine if it's a legitimate process that is supposed to use RunOnce in its operation.
