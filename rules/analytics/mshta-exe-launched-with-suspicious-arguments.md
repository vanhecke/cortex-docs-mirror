# Mshta.exe launched with suspicious arguments
Sev: Low
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution: Mshta (T1218.005)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/mshta-exe-launched-with-suspicious-arguments

## Description

Microsoft HTML application host process has been launched with suspicious arguments, which may indicate malicious intent.

## Attacker's goals

Gain code execution on the host and evade security controls.

## Investigative actions

[shared B0244]
