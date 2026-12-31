# A process is masquerading as a common Microsoft product
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Masquerading (T1036)
ReqData: XDR Agent
Tags: EDR Windows Disguised Processes
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-process-is-masquerading-as-a-common-microsoft-product

## Description

An attacker might leverage common Microsoft software image names to run malicious processes without being caught.

## Attacker's goals

An attacker is attempting to masquerade as a Microsoft software image to execute malicious code.

## Investigative actions

Investigate the executed process image and check if it is malicious. Investigate the actor process that executed the process and check if it is malicious.

## Variations (fields that differ from the rule above)

### An unsigned actor executed masqueraded process which was downloaded from unexpected source
Sev: High

### An unsigned and rare actor executing masqueraded process with uncommon characteristics
Sev: High

### A process that was executed by remote causality actor is masquerading as a common Microsoft product
Sev: Medium

### A process is masquerading as a common Microsoft Lolbin
Sev: Low

### A process running from a commonly abused directory is masquerading as a common Microsoft product
Sev: Low
