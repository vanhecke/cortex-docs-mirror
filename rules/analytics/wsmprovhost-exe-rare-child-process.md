# Wsmprovhost.exe Rare Child Process

ID: analytics/wsmprovhost-exe-rare-child-process
Severity: Low
Type: analytics_bioc
MITRE: Remote Services: Windows Remote Management (T1021.006), Command and Scripting Interpreter: PowerShell (T1059.001)
Tactics: Lateral Movement (TA0008), Execution (TA0002)
Data sources: XDR Agent

The PowerShell host wsmprovhost.exe is a proxy process executed remotely through PowerShell when using Windows Remote Management (WinRM). It has executed a rare child process, which may indicate remote code execution abuse by an attacker.

## Goal

Gain code execution on a remote host.

## Response

Investigate the processes being spawned from Wsmprovhost.exe on the host for malicious indicators. Correlate the initiator process (most likely PowerShell) to the source host and investigate it.
