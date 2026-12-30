# Remote DCOM command execution

ID: analytics/remote-dcom-command-execution
Severity: Low
Type: analytics_bioc
MITRE: Remote Services: Distributed Component Object Model (T1021.003)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Tags: Impacket Analytics

A remotely triggered DCOM initiated a command execution by a host that rarely executes processes using DCOM to other remote hosts.

## Goal

Perform lateral movement to new hosts to expand the foothold within a network.

## Response

Investigate the processes being spawned on the host for malicious activities. Correlate the DCOM call from the source host and understand which software initiated it.

## Variation 1: Remote suspicious DCOM-MMC20.Application command execution

Name: Remote suspicious DCOM-MMC20.Application command execution
Severity: High
Description: A remotely triggered suspicious DCOM-MMC20.Application initiated a command execution by a host that rarely executes processes using DCOM to other remote hosts.

## Variation 2: Remote suspicious DCOM-Excel.Application command execution

Name: Remote suspicious DCOM-Excel.Application command execution
Severity: High
Description: A remotely triggered suspicious DCOM-Excel.Application initiated a command execution by a host that rarely executes processes using DCOM to other remote hosts.

## Variation 3: Remote suspicious DCOM-Outlook.Application command execution

Name: Remote suspicious DCOM-Outlook.Application command execution
Severity: High
Description: A remotely triggered suspicious DCOM-Outlook.Application initiated a command execution by a host that rarely executes processes using DCOM to other remote hosts.

## Variation 4: Remote suspicious DCOM command execution

Name: Remote suspicious DCOM command execution
Severity: Medium
Description: A remotely triggered suspicious DCOM initiated a command execution by a host that rarely executes processes using DCOM to other remote hosts.
