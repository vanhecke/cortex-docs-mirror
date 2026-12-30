# Uncommon Remote Monitoring and Management Tool Binary Written to Disk

ID: analytics/uncommon-remote-monitoring-and-management-tool-binary-written-to-disk
Severity: Informational
Type: analytics_bioc
MITRE: Remote Access Tools (T1219)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: EDR RMM Analytics

A known Remote Monitoring and Management (RMM) tool binary was written to disk. Attackers deploy RMM tools to gain persistent remote access to a compromised endpoint.

## Goal

Establishing persistent remote access to the endpoint via a legitimate RMM tool.

## Response

Check if the RMM product usage is approved in the organization. Ask the owners of the machine if they knowingly installed this software. Investigate the process that wrote the file to disk.

## Variation 1: Uncommon Remote Monitoring and Management Tool Binary Written to Disk by a Web Server Process

Name: Uncommon Remote Monitoring and Management Tool Binary Written to Disk by a Web Server Process
Severity: Medium

## Variation 2: Uncommon Remote Monitoring and Management Tool Binary Written to Disk by an MSI Package from an Unmanaged Location

Name: Uncommon Remote Monitoring and Management Tool Binary Written to Disk by an MSI Package from an Unmanaged Location
Severity: Medium

## Variation 3: Uncommon Remote Monitoring and Management Tool Binary Written to Disk by a Script Host

Name: Uncommon Remote Monitoring and Management Tool Binary Written to Disk by a Script Host
Severity: Medium

## Variation 4: Uncommon Remote Monitoring and Management Tool Binary Written to Disk by an Office Application

Name: Uncommon Remote Monitoring and Management Tool Binary Written to Disk by an Office Application
Severity: Medium

## Variation 5: Uncommon Remote Monitoring and Management Tool Binary Written to Disk to a Temporary Folder by an Uncommon Process

Name: Uncommon Remote Monitoring and Management Tool Binary Written to Disk to a Temporary Folder by an Uncommon Process
Severity: Medium

## Variation 6: Uncommon Remote Monitoring and Management Tool Binary Written to Disk on a Domain Controller

Name: Uncommon Remote Monitoring and Management Tool Binary Written to Disk on a Domain Controller
Severity: Low
