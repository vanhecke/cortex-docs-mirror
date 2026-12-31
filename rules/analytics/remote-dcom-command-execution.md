# Remote DCOM command execution
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Distributed Component Object Model (T1021.003)
ReqData: XDR Agent
Tags: Impacket Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/remote-dcom-command-execution

## Description

A remotely triggered DCOM initiated a command execution by a host that rarely executes processes using DCOM to other remote hosts.

## Attacker's goals

Perform lateral movement to new hosts to expand the foothold within a network.

## Investigative actions

Investigate the processes being spawned on the host for malicious activities. Correlate the DCOM call from the source host and understand which software initiated it.

## Variations (fields that differ from the rule above)

### Remote suspicious DCOM-MMC20.Application command execution
Sev: High

**Description:**
A remotely triggered suspicious DCOM-MMC20.Application initiated a command execution by a host that rarely executes processes using DCOM to other remote hosts.

### Remote suspicious DCOM-Excel.Application command execution
Sev: High

**Description:**
A remotely triggered suspicious DCOM-Excel.Application initiated a command execution by a host that rarely executes processes using DCOM to other remote hosts.

### Remote suspicious DCOM-Outlook.Application command execution
Sev: High

**Description:**
A remotely triggered suspicious DCOM-Outlook.Application initiated a command execution by a host that rarely executes processes using DCOM to other remote hosts.

### Remote suspicious DCOM command execution
Sev: Medium

**Description:**
A remotely triggered suspicious DCOM initiated a command execution by a host that rarely executes processes using DCOM to other remote hosts.
