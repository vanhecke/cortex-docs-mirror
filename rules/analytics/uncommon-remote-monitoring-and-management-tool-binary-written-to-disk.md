# Uncommon Remote Monitoring and Management Tool Binary Written to Disk
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Remote Access Tools (T1219)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: EDR RMM Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-remote-monitoring-and-management-tool-binary-written-to-disk

## Description

A known Remote Monitoring and Management (RMM) tool binary was written to disk. Attackers deploy RMM tools to gain persistent remote access to a compromised endpoint.

## Attacker's goals

Establishing persistent remote access to the endpoint via a legitimate RMM tool.

## Investigative actions

Check if the RMM product usage is approved in the organization. Ask the owners of the machine if they knowingly installed this software. Investigate the process that wrote the file to disk.

## Variations (fields that differ from the rule above)

### Uncommon Remote Monitoring and Management Tool Binary Written to Disk by a Web Server Process
Sev: Medium

### Uncommon Remote Monitoring and Management Tool Binary Written to Disk by an MSI Package from an Unmanaged Location
Sev: Medium

### Uncommon Remote Monitoring and Management Tool Binary Written to Disk by a Script Host
Sev: Medium

### Uncommon Remote Monitoring and Management Tool Binary Written to Disk by an Office Application
Sev: Medium

### Uncommon Remote Monitoring and Management Tool Binary Written to Disk to a Temporary Folder by an Uncommon Process
Sev: Medium

### Uncommon Remote Monitoring and Management Tool Binary Written to Disk on a Domain Controller
Sev: Low
