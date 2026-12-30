# Uncommon software management command executed on an ESXi host

ID: analytics/uncommon-software-management-command-executed-on-an-esxi-host
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
Tactics: Execution (TA0002)
Data sources: VMware virtualization servers syslogs
Tags: Virtualization Command Execution

An uncommon software management command (VIB, component, acceptance level, image profile, or depot) was executed on a virtualization host. Attackers manage host software to install persistent backdoors, lower integrity checks, or remove security components.

## Goal

Install a persistent backdoor VIB, weaken host software integrity checks, or remove security components from the hypervisor.

## Response

Confirm whether the command is part of a planned patching or driver installation on this host. Review who initiated the session on the host around the execution time. List the installed VIBs and the host acceptance level and compare them to a known-good baseline.

## Variation 1: Uncommon command installed unsigned software on an ESXi host

Name: Uncommon command installed unsigned software on an ESXi host
Severity: High
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Compromise Host Software Binary (T1554)
Tactics: Execution (TA0002), Persistence (TA0003)

## Variation 2: Uncommon command force-installed software on an ESXi host

Name: Uncommon command force-installed software on an ESXi host
Severity: High
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Compromise Host Software Binary (T1554)
Tactics: Execution (TA0002), Persistence (TA0003)

## Variation 3: Uncommon command lowered the acceptance level of an ESXi host

Name: Uncommon command lowered the acceptance level of an ESXi host
Severity: High
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Subvert Trust Controls (T1553)
Tactics: Execution (TA0002), Defense Impairment (TA0112)

## Variation 4: Uncommon command changed the software integrity settings of an ESXi host

Name: Uncommon command changed the software integrity settings of an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Subvert Trust Controls (T1553), Downgrade Attack (T1689)
Tactics: Execution (TA0002), Defense Impairment (TA0112)

## Variation 5: Uncommon command installed a VIB or component on an ESXi host

Name: Uncommon command installed a VIB or component on an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Compromise Host Software Binary (T1554)
Tactics: Execution (TA0002), Persistence (TA0003)

## Variation 6: Uncommon command removed a VIB or component from an ESXi host

Name: Uncommon command removed a VIB or component from an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Disable or Modify Tools (T1685)
Tactics: Execution (TA0002), Defense Impairment (TA0112)

## Variation 7: Uncommon command queried the VIBs or acceptance level of an ESXi host

Name: Uncommon command queried the VIBs or acceptance level of an ESXi host
Severity: Low
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Software Discovery (T1518)
Tactics: Execution (TA0002), Discovery (TA0007)
