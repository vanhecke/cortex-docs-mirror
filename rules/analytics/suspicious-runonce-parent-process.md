# Suspicious RunOnce Parent Process
Sev: Low
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder (T1547.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-runonce-parent-process

## Description

Runonce.exe executes commands under the Registry key HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce, typically on computer boot and user login events.

## Attacker's goals

An attacker is trying to perform an action on the system at a later point, achieving persistence.

## Investigative actions

Investigate the endpoint to determine if it's a legitimate process that is supposed to use RunOnce in its operation.
