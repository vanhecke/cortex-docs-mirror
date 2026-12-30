# Uncommon direct virtual machine control command executed on an ESXi host

ID: analytics/uncommon-direct-virtual-machine-control-command-executed-on-an-esxi-host
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
Tactics: Execution (TA0002)
Data sources: VMware virtualization servers syslogs
Tags: Virtualization Command Execution

An uncommon direct virtual machine control command was executed on a virtualization host, and that command is rarely seen running on virtualization hosts in the environment. The host's built-in management utility controls virtual machines directly on the host, bypassing vCenter. It can change the power state of virtual machines, create or remove their snapshots, register or unregister them, and destroy them. Attackers use it to disrupt virtual machines and remove their recovery data before encryption.

## Goal

Control virtual machines directly from the hypervisor shell to disrupt workloads, destroy data and backups, or hide rogue virtual machines from management tools.

## Response

Confirm whether the command is part of a legitimate change / maintenance activity on this host. Review who initiated the session on the host around the execution time. Check whether virtual machines were powered off, destroyed, unregistered, or lost their snapshots on this or other virtualization hosts around the same time.

## Variation 1: Uncommon command used to disrupt multiple virtual machines on an ESXi host

Name: Uncommon command used to disrupt multiple virtual machines on an ESXi host
Severity: High
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Data Destruction (T1485), Inhibit System Recovery (T1490), System Shutdown/Reboot (T1529)
Tactics: Execution (TA0002), Impact (TA0040)

## Variation 2: Uncommon command removed a virtual machine, its disk, or its snapshots on an ESXi host

Name: Uncommon command removed a virtual machine, its disk, or its snapshots on an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Data Destruction (T1485), Inhibit System Recovery (T1490)
Tactics: Execution (TA0002), Impact (TA0040)

## Variation 3: Uncommon command modified the virtual machine inventory on an ESXi host

Name: Uncommon command modified the virtual machine inventory on an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Hide Artifacts (T1564), Hide Artifacts: Run Virtual Instance (T1564.006)
Tactics: Execution (TA0002), Stealth (TA0005)
