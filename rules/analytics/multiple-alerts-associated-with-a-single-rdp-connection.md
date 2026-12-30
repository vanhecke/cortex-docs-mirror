# Multiple alerts associated with a single RDP connection

ID: analytics/multiple-alerts-associated-with-a-single-rdp-connection
Severity: Informational
Type: analytics
MITRE: Remote Services: Remote Desktop Protocol (T1021.001)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Platform Alerts
Tags: Enhanced RDP Analytics

Multiple alerts associated with a single RDP connection were triggered.

## Goal

Adversaries may use RDP for initial access or lateral movement within a network.

## Response

Investigate the source and destination of the RDP communication. Check if this communication is legitimate and expected. Analyze the user and process that initiated the RDP connection.

## Variation 1: Multiple elevated severity alerts associated with a single RDP connection

Name: Multiple elevated severity alerts associated with a single RDP connection
Severity: Medium
Description: RDP-related alerts include at least one medium or higher severity alert.

## Variation 2: Multiple alerts associated with a single RDP connection - high risk-processes

Name: Multiple alerts associated with a single RDP connection - high risk-processes
Severity: Low
Description: RDP-related alerts involve high-risk processes (service management, offensive tools, or script execution).

## Variation 3: Diverse alerts associated with a single RDP connection

Name: Diverse alerts associated with a single RDP connection
Severity: Low
Description: RDP-related alerts show diverse post-connection activity across multiple attack stages.

## Variation 4: Pre-connection activity alongside abnormal RDP connection

Name: Pre-connection activity alongside abnormal RDP connection
Severity: Low
Description: Suspicious activity was detected before an abnormal RDP session was established.
