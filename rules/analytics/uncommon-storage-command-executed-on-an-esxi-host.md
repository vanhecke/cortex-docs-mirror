# Uncommon storage command executed on an ESXi host

ID: analytics/uncommon-storage-command-executed-on-an-esxi-host
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
Tactics: Execution (TA0002)
Data sources: VMware virtualization servers syslogs
Tags: Virtualization Command Execution

An uncommon storage command was executed on a virtualization host. Attackers can use storage commands to take virtual machine storage offline before encryption, or to attach remote storage for staging tools or copying data.

## Goal

Change the host's storage to disrupt virtual machines, prepare for encryption, or stage tools and data.

## Response

Confirm whether the command is part of planned storage work on this host. Review who initiated the session on the host around the execution time. Check the storage targets in the command line and verify they are known to the organization. Look for follow-up activity on the host's storage after the command was executed. Compare the host's datastores and storage devices before and after the command, looking for added, missing, or offline ones, and check whether virtual machines lost access to their disks.

## Variation 1: Uncommon command detached a storage device or datastore from an ESXi host

Name: Uncommon command detached a storage device or datastore from an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Service Stop (T1489), Inhibit System Recovery (T1490)
Tactics: Execution (TA0002), Impact (TA0040)

## Variation 2: Uncommon command added an NFS datastore to an ESXi host

Name: Uncommon command added an NFS datastore to an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Ingress Tool Transfer (T1105), Exfiltration Over Alternative Protocol: Exfiltration Over Unencrypted Non-C2 Protocol (T1048.003)
Tactics: Execution (TA0002), Command and Control (TA0011), Exfiltration (TA0010)
