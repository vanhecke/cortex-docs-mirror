# Possible code downloading from a remote host by Regsvr32
Sev: Medium
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution: Regsvr32 (T1218.010)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-code-downloading-from-a-remote-host-by-regsvr32

## Description

Regsvr32 may be used to fetch arbitrary code from a remote host and execute it without dropping the payload onto the disk. Known to be used for malicious purposes.

## Attacker's goals

Gain code execution on the host and evade security controls.

## Investigative actions

[shared B0248]
