# DSC (Desired State Configuration) lateral movement using PowerShell
Sev: Informational
Tactic: Lateral Movement (TA0008); Execution (TA0002)
Tech: Windows Management Instrumentation (T1047); Remote Services: Windows Remote Management (T1021.006)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/dsc-desired-state-configuration-lateral-movement-using-powershell

## Description

An attacker is using the DSC feature with PowerShell to remotely modify / execute content / components on the machine.

## Attacker's goals

Execute malicious content on and move laterally across machine in the network.

## Investigative actions

Search for suspicious WinRM sessions and the user created them, can be found at Event ID: 4102. Additionally, search for the DSC resource executed and related IOC, can be found at Event IDs: 400 or 4104.

## Variations (fields that differ from the rule above)

### DSC (Desired State Configuration) lateral movement using PowerShell to execute a script
Sev: High

**Description:**
An attacker may use the DSC feature with PowerShell to execute script remotely on a machine.

**Investigative actions:**
Search for suspicious WinRM sessions and the user created them, can be found at Event ID: 4102. Additionally, search for the DSC resource executed and related IOC, can be found at Event IDs: 400 or 4104. The executed script is logged under Event ID 4104.

### DSC (Desired State Configuration) lateral movement using PowerShell to execute a new service
Sev: Medium

**Description:**
An attacker may use the DSC feature with PowerShell to create and execute a service on the host.

### DSC (Desired State Configuration) lateral movement using PowerShell to modify the registry
Sev: Medium

**Description:**
An attacker may use the DSC feature with PowerShell to create/modify/dump registry keys/values.
