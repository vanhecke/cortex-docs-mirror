# Rare WinRM Session

ID: analytics/rare-winrm-session
Severity: Informational
Type: analytics_bioc
MITRE: Remote Services: Windows Remote Management (T1021.006)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent

Windows Remote Management (WinRM) enables users to interact with remote systems in different ways, including running executables on the remote system. WinRM sessions can be established using WinRM/WinRS commands or programs such as PowerShell. Attackers can use WinRM to execute code and move laterally within a compromised network.

## Goal

Windows Remote Management (WinRM) enables users to interact with remote systems in different ways, including running executables on the remote endpoint. WinRM sessions can be established using winrm/winrs commands or programs such as PowerShell. Attackers can use WinRM to execute code and move laterally within a compromised network.

## Response

Investigate the endpoints participating in the session.

## Variation 1: Rare WinRM Session by an RMM actor

Name: Rare WinRM Session by an RMM actor
Severity: Low
Description: Windows Remote Management (WinRM) enables users to interact with remote systems in different ways, including running executables on the remote system. WinRM sessions can be established using WinRM/WinRS commands or programs such as PowerShell. Attackers can use WinRM to execute code and move laterally within a compromised network. The session was initiated by a Remote Monitoring & Management tool.
