# Uncommon NFS datastore management command executed on an ESXi host

ID: analytics/uncommon-nfs-datastore-management-command-executed-on-an-esxi-host
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
Tactics: Execution (TA0002)
Data sources: VMware virtualization servers syslogs
Tags: Virtualization Command Execution

An uncommon command that manages the NFS datastores of an ESXi host was executed, and that command is rarely seen running on virtualization hosts in the environment. An adversary with access to the hypervisor can use it to remove datastores that hold virtual machines or backups, to mount an attacker-controlled NFS share, or to change the credentials used to access NFS datastores.

## Goal

Disrupt virtual machines and recovery by removing NFS datastores, or stage and exfiltrate data through an attacker-controlled NFS share.

## Response

Confirm whether the command is part of a legitimate storage change or maintenance activity on this host. Review who initiated the session on the host around the execution time. Check which NFS datastores are mounted on the host and whether virtual machines lost their storage.

## Variation 1: Uncommon command removed an NFS datastore from an ESXi host

Name: Uncommon command removed an NFS datastore from an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Inhibit System Recovery (T1490)
Tactics: Execution (TA0002), Impact (TA0040)

## Variation 2: Uncommon command mounted a remote NFS share on an ESXi host

Name: Uncommon command mounted a remote NFS share on an ESXi host
Severity: Medium
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: Hypervisor CLI (T1059.012), Ingress Tool Transfer (T1105), Exfiltration Over Alternative Protocol: Exfiltration Over Unencrypted Non-C2 Protocol (T1048.003)
Tactics: Execution (TA0002), Command and Control (TA0011), Exfiltration (TA0010)

## Variation 3: Uncommon command modified the NFS credentials of an ESXi host

Name: Uncommon command modified the NFS credentials of an ESXi host
Severity: Medium
