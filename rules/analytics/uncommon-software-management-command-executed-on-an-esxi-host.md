# Uncommon software management command executed on an ESXi host
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012)
ReqData: VMware virtualization servers syslogs
Tags: Virtualization Command Execution
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-software-management-command-executed-on-an-esxi-host

## Description

An uncommon software management command (VIB, component, acceptance level, image profile, or depot) was executed on a virtualization host. Attackers manage host software to install persistent backdoors, lower integrity checks, or remove security components.

## Attacker's goals

Install a persistent backdoor VIB, weaken host software integrity checks, or remove security components from the hypervisor.

## Investigative actions

Confirm whether the command is part of a planned patching or driver installation on this host. Review who initiated the session on the host around the execution time. List the installed VIBs and the host acceptance level and compare them to a known-good baseline.

## Variations (fields that differ from the rule above)

### Uncommon command installed unsigned software on an ESXi host
Sev: High
Tactic: Execution (TA0002); Persistence (TA0003)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Compromise Host Software Binary (T1554)

### Uncommon command force-installed software on an ESXi host
Sev: High
Tactic: Execution (TA0002); Persistence (TA0003)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Compromise Host Software Binary (T1554)

### Uncommon command lowered the acceptance level of an ESXi host
Sev: High
Tactic: Execution (TA0002); Defense Impairment (TA0112)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Subvert Trust Controls (T1553)

### Uncommon command changed the software integrity settings of an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Defense Impairment (TA0112)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Subvert Trust Controls (T1553); Downgrade Attack (T1689)

### Uncommon command installed a VIB or component on an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Persistence (TA0003)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Compromise Host Software Binary (T1554)

### Uncommon command removed a VIB or component from an ESXi host
Sev: Medium
Tactic: Execution (TA0002); Defense Impairment (TA0112)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Disable or Modify Tools (T1685)

### Uncommon command queried the VIBs or acceptance level of an ESXi host
Sev: Low
Tactic: Execution (TA0002); Discovery (TA0007)
Tech: Command and Scripting Interpreter: Hypervisor CLI (T1059.012); Software Discovery (T1518)
