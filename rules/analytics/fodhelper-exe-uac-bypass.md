# Fodhelper.exe UAC bypass
Sev: Medium
Tactic: Privilege Escalation (TA0004)
Tech: Abuse Elevation Control Mechanism: Bypass User Account Control (T1548.002)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/fodhelper-exe-uac-bypass

## Description

Attackers may use Fodhelper.exe to bypass UAC (User Account Control) by having it spawn their malicious process.

## Attacker's goals

Gain higher privileges by bypassing the User Account Control (UAC).

## Investigative actions

Search for a registry event that changes the key Software\Classes\ms-settings. Review the process that made the registry key. Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
