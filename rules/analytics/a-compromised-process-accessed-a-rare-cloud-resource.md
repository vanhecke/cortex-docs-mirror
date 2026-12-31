# A compromised process accessed a rare cloud resource
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071)
ReqData: XDR Agent; XDR Agent with eXtended Threat Hunting (XTH)
Tags: EDR Windows C2 Analytics
ActP: 14 Days
TestP: 2 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-compromised-process-accessed-a-rare-cloud-resource

## Description

A compromised process accessed a rare cloud resource.

## Attacker's goals

Communicate with the attacker's Command and Control (C2) infrastructure while leveraging a compromised process to evade detection.

## Investigative actions

Investigate the compromised process. Identify the rare cloud resource accessed, is it managed by your organization?

## Variations (fields that differ from the rule above)

### An injected process accessed a rare cloud resource

**Description:**
An injected process accessed a rare cloud resource.

### A process sideloading a DLL accessed a rare cloud resource with unusual parameters
Sev: Medium

**Description:**
A process sideloading a DLL accessed a rare cloud resource with unusual parameters.

### A process compromised by DLL sideloading accessed a rare cloud resource

**Description:**
A process compromised by DLL sideloading accessed a rare cloud resource.
