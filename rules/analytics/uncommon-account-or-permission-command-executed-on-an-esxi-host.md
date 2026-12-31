# Uncommon account or permission command executed on an ESXi host
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
ReqData: VMware virtualization servers syslogs
Tags: Virtualization Command Execution
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-account-or-permission-command-executed-on-an-esxi-host

## Description

An uncommon command that lists, creates, changes or removes local user accounts or their permissions was executed on an ESXi host. Attackers use these commands to create backdoor administrator accounts, take over or lock the root account, and revoke the access of legitimate administrators.

## Attacker's goals

Keep administrator access to the host through a backdoor account, or lock legitimate administrators out before disrupting the virtual machines.

## Investigative actions

Confirm whether the command is part of a planned account change on this host. Review who initiated the session on the host around the execution time. List the local accounts and permissions of the host, and check for new accounts, new administrators, or a changed root password on this or other virtualization hosts around the same time.

## Variations (fields that differ from the rule above)

### Uncommon command changed the root account on an ESXi host
Sev: High
Tactic: Execution (TA0002); Persistence (TA0003); Impact (TA0040)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Account Manipulation (T1098); Account Access Removal (T1531)

### Uncommon command granted administrator rights on an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Account Manipulation (T1098); Account Manipulation: Additional Local or Domain Groups (T1098.007)

### Uncommon command created or changed a local account on an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Persistence (TA0003)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Account Manipulation (T1098); Create Account: Local Account (T1136.001)

### Uncommon command revoked account access on an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Impact (TA0040)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Account Access Removal (T1531)
