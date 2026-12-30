# Uncommon direct host configuration command executed on an ESXi host

ID: analytics/uncommon-direct-host-configuration-command-executed-on-an-esxi-host
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
Tactics: Execution (TA0002)
Data sources: VMware virtualization servers syslogs
Tags: Virtualization Command Execution

An uncommon direct host configuration command was executed on a virtualization host, and that command is rarely seen running on virtualization hosts in the environment. The host's built-in management utility controls the host directly, bypassing vCenter. It can change host security settings, enable remote shell access, put the host into maintenance mode, and remove datastores. Attackers use it to open access to the host and to cut virtual machines off from their storage.

## Goal

Control the host directly from the hypervisor shell to weaken its security settings, open remote access, or disrupt virtual machines by removing their storage.

## Response

Confirm whether the command is part of a legitimate change / maintenance activity on this host. Review who initiated the session on the host around the execution time. Check for SSH or ESXi Shell logins to the host after the command, and for changes to the host security settings or datastores on this or other virtualization hosts around the same time.

## Variation 1: Uncommon command weakened host security and enabled shell access on an ESXi host

Name: Uncommon command weakened host security and enabled shell access on an ESXi host
Severity: High
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Disable or Modify Tools (T1685), Disable or Modify System Firewall (T1686), Remote Services (T1021), Remote Services: SSH (T1021.004)
Tactics: Execution (TA0002), Defense Impairment (TA0112), Lateral Movement (TA0008)

## Variation 2: Uncommon command destroyed or removed a datastore on an ESXi host

Name: Uncommon command destroyed or removed a datastore on an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Data Destruction (T1485), Service Stop (T1489)
Tactics: Execution (TA0002), Impact (TA0040)

## Variation 3: Uncommon command weakened host security controls on an ESXi host

Name: Uncommon command weakened host security controls on an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Disable or Modify Tools (T1685), Disable or Modify System Firewall (T1686)
Tactics: Execution (TA0002), Defense Impairment (TA0112)

## Variation 4: Uncommon command enabled shell access on an ESXi host

Name: Uncommon command enabled shell access on an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Remote Services (T1021), Remote Services: SSH (T1021.004)
Tactics: Execution (TA0002), Lateral Movement (TA0008)

## Variation 5: Uncommon command put an ESXi host into maintenance mode

Name: Uncommon command put an ESXi host into maintenance mode
Severity: Low
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012), System Shutdown/Reboot (T1529), Service Stop (T1489)
Tactics: Execution (TA0002), Impact (TA0040)
