# Uncommon VNC server communication

ID: analytics/uncommon-vnc-server-communication
Severity: Low
Type: analytics_bioc
MITRE: Remote Access Tools (T1219), Remote Services: VNC (T1021.005)
Tactics: Command and Control (TA0011), Lateral Movement (TA0008)
Data sources: XDR Agent

Uncommon VNC server network traffic was observed.

## Goal

Accessing a remote machine with full interactive graphic interface capabilities.

## Response

Check if the product usage is approved. Check if it was executed remotely or locally.

## Variation 1: Uncommon VNC scanning activity detected from a scanning tool

Name: Uncommon VNC scanning activity detected from a scanning tool
Severity: Medium
Description: An uncommon VNC scanning network traffic was observed from a scanning tool.

## Variation 2: Uncommon VNC server communication from an unmanaged previously unseen external host

Name: Uncommon VNC server communication from an unmanaged previously unseen external host
Description: Uncommon VNC server network traffic was observed from an unmanaged, previously unseen external host.
Response: Check the external client's IP address. Check if the product usage is approved. Check if it was executed remotely or locally.

## Variation 3: Partially uncommon VNC server communication

Name: Partially uncommon VNC server communication
Severity: Informational

## Variation 4: Uncommon VNC server connection

Name: Uncommon VNC server connection
Severity: Informational
Description: An uncommon VNC Server network connection was observed.
