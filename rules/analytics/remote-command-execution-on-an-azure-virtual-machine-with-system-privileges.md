# Remote command execution on an Azure virtual machine with System privileges
Sev: Informational
Tactic: Execution (TA0002); Lateral Movement (TA0008)
Tech: Cloud Administration Command (T1651); Command and Scripting Interpreter: Cloud API (T1059.009); Remote Services: Cloud Services (T1021.007)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/remote-command-execution-on-an-azure-virtual-machine-with-system-privileges

## Description

An Azure virtual machine executed PowerShell or shell commands with System/root privileges via the Azure control plane.

## Attacker's goals

Execute arbitrary code inside a VM without needing SSH/RDP or any open inbound network path.

## Investigative actions

Identify the target VM resource and the subscription / resource group it belongs to. Retrieve the script payload sent via Run Command. Verify whether the calling identity is normally entitled to perform VM Run Command on this VM. Check for related anomalies on the same identity.

## Variations (fields that differ from the rule above)

### Unusual Azure VM remote command execution
Sev: Low

### First Azure VM remote command execution on this VM
