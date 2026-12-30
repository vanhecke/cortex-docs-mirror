# DSC (Desired State Configuration) lateral movement using PowerShell

ID: analytics/dsc-desired-state-configuration-lateral-movement-using-powershell
Severity: Informational
Type: analytics_bioc
MITRE: Windows Management Instrumentation (T1047), Remote Services: Windows Remote Management (T1021.006)
Tactics: Lateral Movement (TA0008), Execution (TA0002)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LOLBIN Execution Analytics

An attacker is using the DSC feature with PowerShell to remotely modify / execute content / components on the machine.

## Goal

Execute malicious content on and move laterally across machine in the network.

## Response

Search for suspicious WinRM sessions and the user created them, can be found at Event ID: 4102. Additionally, search for the DSC resource executed and related IOC, can be found at Event IDs: 400 or 4104.

## Variation 1: DSC (Desired State Configuration) lateral movement using PowerShell to execute a script

Name: DSC (Desired State Configuration) lateral movement using PowerShell to execute a script
Severity: High
Description: An attacker may use the DSC feature with PowerShell to execute script remotely on a machine.
Response: Search for suspicious WinRM sessions and the user created them, can be found at Event ID: 4102. Additionally, search for the DSC resource executed and related IOC, can be found at Event IDs: 400 or 4104. The executed script is logged under Event ID 4104.

## Variation 2: DSC (Desired State Configuration) lateral movement using PowerShell to execute a new service

Name: DSC (Desired State Configuration) lateral movement using PowerShell to execute a new service
Severity: Medium
Description: An attacker may use the DSC feature with PowerShell to create and execute a service on the host.

## Variation 3: DSC (Desired State Configuration) lateral movement using PowerShell to modify the registry

Name: DSC (Desired State Configuration) lateral movement using PowerShell to modify the registry
Severity: Medium
Description: An attacker may use the DSC feature with PowerShell to create/modify/dump registry keys/values.
