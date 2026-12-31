# Uncommon virtual machine or host disruption command executed on an ESXi host
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
ReqData: VMware virtualization servers syslogs
Tags: Virtualization Command Execution
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-virtual-machine-or-host-disruption-command-executed-on-an-esxi-host

## Description

An uncommon command that lists or stops virtual machines, reboots the host or changes its maintenance mode, or reads or changes the welcome message was executed on a virtualization host. Ransomware operators use these commands to find and stop running virtual machines before encrypting the datastores, and to replace the welcome message with a ransom note.

## Attacker's goals

Stop virtual machines or the host to disrupt services or prepare the datastores for encryption.

## Investigative actions

Confirm whether the command is part of a planned maintenance task on this host. Review who initiated the session on the host around the execution time. Check whether virtual machines on the host were stopped, whether the host rebooted or entered maintenance mode, and whether the welcome message of the host changed.

## Variations (fields that differ from the rule above)

### Uncommon command killed a virtual machine process on an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Impact (TA0040)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); System Shutdown/Reboot (T1529)

### Uncommon command shut down, rebooted, or put an ESXi host into maintenance mode
Sev: Medium
Tactic: Execution (TA0002); Impact (TA0040)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); System Shutdown/Reboot (T1529)

### Uncommon command changed the welcome message of an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Impact (TA0040)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Defacement: Internal Defacement (T1491.001)
