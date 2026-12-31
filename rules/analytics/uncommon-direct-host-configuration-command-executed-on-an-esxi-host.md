# Uncommon direct host configuration command executed on an ESXi host
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
ReqData: VMware virtualization servers syslogs
Tags: Virtualization Command Execution
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-direct-host-configuration-command-executed-on-an-esxi-host

## Description

An uncommon direct host configuration command was executed on a virtualization host, and that command is rarely seen running on virtualization hosts in the environment. The host's built-in management utility controls the host directly, bypassing vCenter. It can change host security settings, enable remote shell access, put the host into maintenance mode, and remove datastores. Attackers use it to open access to the host and to cut virtual machines off from their storage.

## Attacker's goals

Control the host directly from the hypervisor shell to weaken its security settings, open remote access, or disrupt virtual machines by removing their storage.

## Investigative actions

Confirm whether the command is part of a legitimate change / maintenance activity on this host. Review who initiated the session on the host around the execution time. Check for SSH or ESXi Shell logins to the host after the command, and for changes to the host security settings or datastores on this or other virtualization hosts around the same time.

## Variations (fields that differ from the rule above)

### Uncommon command weakened host security and enabled shell access on an ESXi host
Sev: High
Tactic: Execution (TA0002); Defense Impairment (TA0112); Lateral Movement (TA0008)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Disable or Modify Tools (T1685); Disable or Modify System Firewall (T1686); Remote Services (T1021); Remote Services: SSH (T1021.004)

### Uncommon command destroyed or removed a datastore on an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Impact (TA0040)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Data Destruction (T1485); Service Stop (T1489)

### Uncommon command weakened host security controls on an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Defense Impairment (TA0112)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Disable or Modify Tools (T1685); Disable or Modify System Firewall (T1686)

### Uncommon command enabled shell access on an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Lateral Movement (TA0008)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Remote Services (T1021); Remote Services: SSH (T1021.004)

### Uncommon command put an ESXi host into maintenance mode
Sev: Low
Tactic: Execution (TA0002); Impact (TA0040)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012); System Shutdown/Reboot (T1529); Service Stop (T1489)
