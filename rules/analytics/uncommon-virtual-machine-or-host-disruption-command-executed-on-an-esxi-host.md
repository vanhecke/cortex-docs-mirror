# Uncommon virtual machine or host disruption command executed on an ESXi host

ID: analytics/uncommon-virtual-machine-or-host-disruption-command-executed-on-an-esxi-host
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
Tactics: Execution (TA0002)
Data sources: VMware virtualization servers syslogs
Tags: Virtualization Command Execution

An uncommon command that lists or stops virtual machines, reboots the host or changes its maintenance mode, or reads or changes the welcome message was executed on a virtualization host. Ransomware operators use these commands to find and stop running virtual machines before encrypting the datastores, and to replace the welcome message with a ransom note.

## Goal

Stop virtual machines or the host to disrupt services or prepare the datastores for encryption.

## Response

Confirm whether the command is part of a planned maintenance task on this host. Review who initiated the session on the host around the execution time. Check whether virtual machines on the host were stopped, whether the host rebooted or entered maintenance mode, and whether the welcome message of the host changed.

## Variation 1: Uncommon command killed a virtual machine process on an ESXi host

Name: Uncommon command killed a virtual machine process on an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), System Shutdown/Reboot (T1529)
Tactics: Execution (TA0002), Impact (TA0040)

## Variation 2: Uncommon command shut down, rebooted, or put an ESXi host into maintenance mode

Name: Uncommon command shut down, rebooted, or put an ESXi host into maintenance mode
Severity: Medium
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), System Shutdown/Reboot (T1529)
Tactics: Execution (TA0002), Impact (TA0040)

## Variation 3: Uncommon command changed the welcome message of an ESXi host

Name: Uncommon command changed the welcome message of an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Defacement: Internal Defacement (T1491.001)
Tactics: Execution (TA0002), Impact (TA0040)
