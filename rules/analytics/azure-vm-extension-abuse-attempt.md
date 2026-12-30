# Azure VM extension abuse attempt

ID: analytics/azure-vm-extension-abuse-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Cloud Administration Command (T1651), Command and Scripting Interpreter: Cloud API (T1059.009), Account Manipulation (T1098), Disable or Modify Tools (T1685)
Tactics: Execution (TA0002), Persistence (TA0003), Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud

A suspicious Azure VM extension operation was detected. Attackers can use CustomScriptExtension to execute arbitrary scripts on VMs, VMAccessExtension to reset local passwords for persistence, or delete the IaaSAntimalware extension to disable antimalware protection and evade detection.

## Goal

Execute arbitrary code on VMs without network access (CustomScriptExtension). Gain persistent access by resetting local admin passwords (VMAccessExtension). Disable antimalware to deploy malware undetected (IaaSAntimalware deletion).

## Response

Identify the extension type involved (CustomScriptExtension, VMAccessExtension, IaaSAntimalware). For CustomScriptExtension: review the script payload executed on the VM. For VMAccessExtension: check if local admin credentials were reset and audit subsequent logins. For IaaSAntimalware deletion: verify the virtual machine audit log after the extension was removed. Verify whether the identity performing the operation is authorized to manage VM extensions. Check for correlated suspicious activity such as new role assignments or lateral movement.

## Variation 1: Unusual azure VM extension abuse

Name: Unusual azure VM extension abuse
Severity: Low
