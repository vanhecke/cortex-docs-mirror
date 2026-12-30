# Remote command execution on an Azure virtual machine with System privileges

ID: analytics/remote-command-execution-on-an-azure-virtual-machine-with-system-privileges
Severity: Informational
Type: analytics_bioc
MITRE: Cloud Administration Command (T1651), Command and Scripting Interpreter: Cloud API (T1059.009), Remote Services: Cloud Services (T1021.007)
Tactics: Execution (TA0002), Lateral Movement (TA0008)
Data sources: Azure Audit Log
Modules: Cloud

An Azure virtual machine executed PowerShell or shell commands with System/root privileges via the Azure control plane.

## Goal

Execute arbitrary code inside a VM without needing SSH/RDP or any open inbound network path.

## Response

Identify the target VM resource and the subscription / resource group it belongs to. Retrieve the script payload sent via Run Command. Verify whether the calling identity is normally entitled to perform VM Run Command on this VM. Check for related anomalies on the same identity.

## Variation 1: Unusual Azure VM remote command execution

Name: Unusual Azure VM remote command execution
Severity: Low

## Variation 2: First Azure VM remote command execution on this VM

Name: First Azure VM remote command execution on this VM
