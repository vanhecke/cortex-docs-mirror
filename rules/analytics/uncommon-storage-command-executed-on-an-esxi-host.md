# Uncommon storage command executed on an ESXi host
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
ReqData: VMware virtualization servers syslogs
Tags: Virtualization Command Execution
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-storage-command-executed-on-an-esxi-host

## Description

An uncommon storage command was executed on a virtualization host. Attackers can use storage commands to take virtual machine storage offline before encryption, or to attach remote storage for staging tools or copying data.

## Attacker's goals

Change the host's storage to disrupt virtual machines, prepare for encryption, or stage tools and data.

## Investigative actions

Confirm whether the command is part of planned storage work on this host. Review who initiated the session on the host around the execution time. Check the storage targets in the command line and verify they are known to the organization. Look for follow-up activity on the host's storage after the command was executed. Compare the host's datastores and storage devices before and after the command, looking for added, missing, or offline ones, and check whether virtual machines lost access to their disks.

## Variations (fields that differ from the rule above)

### Uncommon command detached a storage device or datastore from an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Impact (TA0040)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Service Stop (T1489); Inhibit System Recovery (T1490)

### Uncommon command added an NFS datastore to an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Command and Control (TA0011); Exfiltration (TA0010)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Ingress Tool Transfer (T1105); Exfiltration Over Alternative Protocol: Exfiltration Over Unencrypted Non-C2 Protocol (T1048.003)
