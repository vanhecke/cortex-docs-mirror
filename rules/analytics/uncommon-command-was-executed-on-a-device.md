# Uncommon command was executed on a device

ID: analytics/uncommon-command-was-executed-on-a-device
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter (T1059)
Tactics: Execution (TA0002)
Data sources: VMware virtualization servers syslogs

An uncommon command was executed. This behavior may indicate an adversary who gained access to the device.

## Goal

Execute tooling, shells, or other malicious commands on the device.

## Response

Confirm whether the command is part of a legitimate change / maintenance activity on this device. Review who initiated the session on the device around the execution time. Check whether the same uncommon command appears on other devices.

## Variation 1: Uncommon sensitive command was executed on a device

Name: Uncommon sensitive command was executed on a device
