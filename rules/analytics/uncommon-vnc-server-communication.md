# Uncommon VNC server communication
Sev: Low
Tactic: Command and Control (TA0011); Lateral Movement (TA0008)
Tech: Remote Access Tools (T1219); Remote Services: VNC (T1021.005)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-vnc-server-communication

## Description

Uncommon VNC server network traffic was observed.

## Attacker's goals

Accessing a remote machine with full interactive graphic interface capabilities.

## Investigative actions

Check if the product usage is approved. Check if it was executed remotely or locally.

## Variations (fields that differ from the rule above)

### Uncommon VNC scanning activity detected from a scanning tool
Sev: Medium

**Description:**
An uncommon VNC scanning network traffic was observed from a scanning tool.

### Uncommon VNC server communication from an unmanaged previously unseen external host

**Description:**
Uncommon VNC server network traffic was observed from an unmanaged, previously unseen external host.

**Investigative actions:**
Check the external client's IP address. Check if the product usage is approved. Check if it was executed remotely or locally.

### Partially uncommon VNC server communication
Sev: Informational

### Uncommon VNC server connection
Sev: Informational

**Description:**
An uncommon VNC Server network connection was observed.
