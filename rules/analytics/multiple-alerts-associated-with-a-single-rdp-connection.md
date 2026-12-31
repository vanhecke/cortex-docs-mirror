# Multiple alerts associated with a single RDP connection
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Remote Desktop Protocol (T1021.001)
ReqData: Palo Alto Networks Platform Alerts
Tags: Enhanced RDP Analytics
ActP: 14 Days
TestP: 3 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-alerts-associated-with-a-single-rdp-connection

## Description

Multiple alerts associated with a single RDP connection were triggered.

## Attacker's goals

Adversaries may use RDP for initial access or lateral movement within a network.

## Investigative actions

Investigate the source and destination of the RDP communication. Check if this communication is legitimate and expected. Analyze the user and process that initiated the RDP connection.

## Variations (fields that differ from the rule above)

### Multiple elevated severity alerts associated with a single RDP connection
Sev: Medium

**Description:**
RDP-related alerts include at least one medium or higher severity alert.

### Multiple alerts associated with a single RDP connection - high risk-processes
Sev: Low

**Description:**
RDP-related alerts involve high-risk processes (service management, offensive tools, or script execution).

### Diverse alerts associated with a single RDP connection
Sev: Low

**Description:**
RDP-related alerts show diverse post-connection activity across multiple attack stages.

### Pre-connection activity alongside abnormal RDP connection
Sev: Low

**Description:**
Suspicious activity was detected before an abnormal RDP session was established.
