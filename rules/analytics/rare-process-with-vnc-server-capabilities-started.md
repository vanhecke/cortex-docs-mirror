# Rare process with VNC server capabilities started
Sev: Low
Tactic: Command and Control (TA0011); Lateral Movement (TA0008)
Tech: Remote Access Tools (T1219); Remote Services: VNC (T1021.005)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-process-with-vnc-server-capabilities-started

## Description

A rare process with VNC server capabilities was started.

## Attacker's goals

Accessing a remote machine with full interactive graphic interface capabilities.

## Investigative actions

Check if the product usage is approved. Check if it was executed remotely or locally.
