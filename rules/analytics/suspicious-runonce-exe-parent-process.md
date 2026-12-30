# Suspicious runonce.exe parent process

ID: analytics/suspicious-runonce-exe-parent-process
Severity: Low
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder (T1547.001)
Tactics: Persistence (TA0003)
Data sources: XDR Agent

Runonce.exe executes commands under the Registry key HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce, typically on computer boot and user logon events.

## Goal

Command execution and persistence on the host.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
