# Uncommon direct virtual machine control command executed on an ESXi host
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
ReqData: VMware virtualization servers syslogs
Tags: Virtualization Command Execution
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-direct-virtual-machine-control-command-executed-on-an-esxi-host

## Description

An uncommon direct virtual machine control command was executed on a virtualization host, and that command is rarely seen running on virtualization hosts in the environment. The host's built-in management utility controls virtual machines directly on the host, bypassing vCenter. It can change the power state of virtual machines, create or remove their snapshots, register or unregister them, and destroy them. Attackers use it to disrupt virtual machines and remove their recovery data before encryption.

## Attacker's goals

Control virtual machines directly from the hypervisor shell to disrupt workloads, destroy data and backups, or hide rogue virtual machines from management tools.

## Investigative actions

Confirm whether the command is part of a legitimate change / maintenance activity on this host. Review who initiated the session on the host around the execution time. Check whether virtual machines were powered off, destroyed, unregistered, or lost their snapshots on this or other virtualization hosts around the same time.

## Variations (fields that differ from the rule above)

### Uncommon command used to disrupt multiple virtual machines on an ESXi host
Sev: High
Tactic: Execution (TA0002); Impact (TA0040)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Data Destruction (T1485); Inhibit System Recovery (T1490); System Shutdown/Reboot (T1529)

### Uncommon command removed a virtual machine, its disk, or its snapshots on an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Impact (TA0040)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Data Destruction (T1485); Inhibit System Recovery (T1490)

### Uncommon command modified the virtual machine inventory on an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Stealth (TA0005)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Hide Artifacts (T1564); Hide Artifacts: Run Virtual Instance (T1564.006)
