# Uncommon command changed an advanced setting on an ESXi host
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
ReqData: VMware virtualization servers syslogs
Tags: Virtualization Command Execution
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-command-changed-an-advanced-setting-on-an-esxi-host

## Description

An uncommon command changed an advanced or kernel setting on a virtualization host, and that command is rarely seen running on virtualization hosts in the environment. The host's legacy advanced configuration utility changes host settings directly, bypassing vCenter. Attackers use it to switch off host protections, such as the restriction that only signed, installed binaries may run, before deploying their own tools.

## Attacker's goals

Change the hypervisor's advanced or kernel settings to switch off host protections and run unsigned tools on the host.

## Investigative actions

Confirm whether the setting change is part of a legitimate change / maintenance activity on this host. Review who initiated the session on the host around the execution time. Check whether the changed setting weakens a host protection, and whether unknown binaries were executed on the host after the change.

## Variations (fields that differ from the rule above)

### Uncommon command allowed unsigned binaries to run on an ESXi host
Sev: High
Tactic: Execution (TA0002); Defense Impairment (TA0112)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Disable or Modify Tools (T1685)

### Uncommon command hid shell access warnings on an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Defense Impairment (TA0112)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Disable or Modify Tools (T1685)
