# Suspicious runonce.exe parent process
Sev: Low
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder (T1547.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 6 Hours
src: analytics-alerts/alerts-by-name/suspicious-runonce-exe-parent-process

## Description

Runonce.exe executes commands under the Registry key HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce, typically on computer boot and user logon events.

## Attacker's goals

Command execution and persistence on the host.

## Investigative actions

[shared B0244]
