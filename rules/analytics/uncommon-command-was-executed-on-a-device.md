# Uncommon command was executed on a device
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter (T1059)
ReqData: VMware virtualization servers syslogs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-command-was-executed-on-a-device

## Description

An uncommon command was executed. This behavior may indicate an adversary who gained access to the device.

## Attacker's goals

Execute tooling, shells, or other malicious commands on the device.

## Investigative actions

Confirm whether the command is part of a legitimate change / maintenance activity on this device. Review who initiated the session on the device around the execution time. Check whether the same uncommon command appears on other devices.

## Variations (fields that differ from the rule above)

### Uncommon sensitive command was executed on a device
