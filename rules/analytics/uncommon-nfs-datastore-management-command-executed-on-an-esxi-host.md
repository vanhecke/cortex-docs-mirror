# Uncommon NFS datastore management command executed on an ESXi host
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
ReqData: VMware virtualization servers syslogs
Tags: Virtualization Command Execution
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-nfs-datastore-management-command-executed-on-an-esxi-host

## Description

An uncommon command that manages the NFS datastores of an ESXi host was executed, and that command is rarely seen running on virtualization hosts in the environment. An adversary with access to the hypervisor can use it to remove datastores that hold virtual machines or backups, to mount an attacker-controlled NFS share, or to change the credentials used to access NFS datastores.

## Attacker's goals

Disrupt virtual machines and recovery by removing NFS datastores, or stage and exfiltrate data through an attacker-controlled NFS share.

## Investigative actions

Confirm whether the command is part of a legitimate storage change or maintenance activity on this host. Review who initiated the session on the host around the execution time. Check which NFS datastores are mounted on the host and whether virtual machines lost their storage.

## Variations (fields that differ from the rule above)

### Uncommon command removed an NFS datastore from an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Impact (TA0040)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Inhibit System Recovery (T1490)

### Uncommon command mounted a remote NFS share on an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Command and Control (TA0011); Exfiltration (TA0010)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Ingress Tool Transfer (T1105); Exfiltration Over Alternative Protocol: Exfiltration Over Unencrypted Non-C2 Protocol (T1048.003)

### Uncommon command modified the NFS credentials of an ESXi host
Sev: Medium
