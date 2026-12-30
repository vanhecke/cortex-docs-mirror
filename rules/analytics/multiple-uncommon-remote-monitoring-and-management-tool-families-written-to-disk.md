# Multiple Uncommon Remote Monitoring and Management Tool Families Written to Disk

ID: analytics/multiple-uncommon-remote-monitoring-and-management-tool-families-written-to-disk
Severity: Medium
Type: analytics
MITRE: Remote Access Tools (T1219), External Remote Services (T1133)
Tactics: Command and Control (TA0011), Persistence (TA0003)
Data sources: Palo Alto Networks Platform Alerts
Tags: EDR RMM Analytics

Binaries of two or more different Remote Monitoring and Management (RMM) tool families were written to the same endpoint within a day, at least one of them in an abnormal delivery context. Attackers often deploy several RMM tools so that remote access survives the removal of any one of them.

## Goal

Establishing redundant persistent remote access to the endpoint via several legitimate RMM tools.

## Response

Check if each RMM product is approved in the organization. Investigate the processes that wrote the RMM binaries and how they were launched. Look for remote sessions or network connections made by the RMM tools after they were written.
