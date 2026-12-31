# Common third-party software name masquerading
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Masquerading (T1036)
ReqData: XDR Agent
Tags: EDR Windows Disguised Processes
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/common-third-party-software-name-masquerading

## Description

An attacker might leverage common third-party software image names to run malicious processes without being caught.

## Attacker's goals

An attacker is attempting to masquerade as a common third-party software image to execute malicious code.

## Investigative actions

Investigate the executed process image and check if it is malicious. Investigate the actor process that executed the process and check if it is malicious.

## Variations (fields that differ from the rule above)

### Common third-party software name masquerading which was downloaded from an unexpected source
Sev: Low

### Common third-party software name masquerading with uncommon characteristics by actor with uncommon characteristics
Sev: Low
