# Uncommon command changed an advanced setting on an ESXi host

ID: analytics/uncommon-command-changed-an-advanced-setting-on-an-esxi-host
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
Tactics: Execution (TA0002)
Data sources: VMware virtualization servers syslogs
Tags: Virtualization Command Execution

An uncommon command changed an advanced or kernel setting on a virtualization host, and that command is rarely seen running on virtualization hosts in the environment. The host's legacy advanced configuration utility changes host settings directly, bypassing vCenter. Attackers use it to switch off host protections, such as the restriction that only signed, installed binaries may run, before deploying their own tools.

## Goal

Change the hypervisor's advanced or kernel settings to switch off host protections and run unsigned tools on the host.

## Response

Confirm whether the setting change is part of a legitimate change / maintenance activity on this host. Review who initiated the session on the host around the execution time. Check whether the changed setting weakens a host protection, and whether unknown binaries were executed on the host after the change.

## Variation 1: Uncommon command allowed unsigned binaries to run on an ESXi host

Name: Uncommon command allowed unsigned binaries to run on an ESXi host
Severity: High
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Disable or Modify Tools (T1685)
Tactics: Execution (TA0002), Defense Impairment (TA0112)

## Variation 2: Uncommon command hid shell access warnings on an ESXi host

Name: Uncommon command hid shell access warnings on an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Disable or Modify Tools (T1685)
Tactics: Execution (TA0002), Defense Impairment (TA0112)
