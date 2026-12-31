# Wsmprovhost.exe Rare Child Process
Sev: Low
Tactic: Lateral Movement (TA0008); Execution (TA0002)
Tech: Remote Services: Windows Remote Management (T1021.006); Command and Scripting Interpreter: PowerShell (T1059.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/wsmprovhost-exe-rare-child-process

## Description

The PowerShell host wsmprovhost.exe is a proxy process executed remotely through PowerShell when using Windows Remote Management (WinRM). It has executed a rare child process, which may indicate remote code execution abuse by an attacker.

## Attacker's goals

Gain code execution on a remote host.

## Investigative actions

Investigate the processes being spawned from Wsmprovhost.exe on the host for malicious indicators. Correlate the initiator process (most likely PowerShell) to the source host and investigate it.
