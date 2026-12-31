# Suspicious disablement of the Windows Firewall
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify System Firewall (T1686)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/suspicious-disablement-of-the-windows-firewall

## Description

The Windows Firewall has been disabled. Malware may turn it off to exfiltrate data and communicate with C2 servers.

## Attacker's goals

An attacker may turn the firewall off to exfiltrate data and communicate with C2 servers.

## Investigative actions

Check whether the command line executed is benign or normal for the host and/or user performing it. Investigate the endpoint to determine if the process is legitimately disabling the firewall.
