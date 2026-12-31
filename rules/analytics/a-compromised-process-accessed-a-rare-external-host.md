# A compromised process accessed a rare external host
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071)
ReqData: XDR Agent; XDR Agent with eXtended Threat Hunting (XTH)
Tags: EDR Windows C2 Analytics
ActP: 14 Days
TestP: 2 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-compromised-process-accessed-a-rare-external-host

## Description

A compromised process accessed a rare external host.

## Attacker's goals

Communicate with the attacker's Command and Control (C2) infrastructure while leveraging a compromised process to evade detection.

## Investigative actions

Investigate the compromised process. Check the rare remote host.

## Variations (fields that differ from the rule above)

### An injected process accessed a rare external host
Sev: Informational

**Description:**
An injected process accessed a rare external host.

### A process compromised by DLL sideloading accessed a rare external host and transferred a large amount of data
Sev: High

**Description:**
A process compromised by DLL sideloading accessed a rare external host and transferred a large amount of data.

### A process sideloading a DLL accessed a rare external host with unusual characteristics
Sev: Medium

**Description:**
A process sideloading a DLL accessed a rare external host with unusual characteristics.

### A process compromised by DLL sideloading accessed a rare external host
Sev: Informational

**Description:**
A process compromised by DLL sideloading accessed a rare external host.
