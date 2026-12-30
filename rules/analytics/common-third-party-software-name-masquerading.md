# Common third-party software name masquerading

ID: analytics/common-third-party-software-name-masquerading
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading (T1036)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: EDR Windows Disguised Processes

An attacker might leverage common third-party software image names to run malicious processes without being caught.

## Goal

An attacker is attempting to masquerade as a common third-party software image to execute malicious code.

## Response

Investigate the executed process image and check if it is malicious. Investigate the actor process that executed the process and check if it is malicious.

## Variation 1: Common third-party software name masquerading which was downloaded from an unexpected source

Name: Common third-party software name masquerading which was downloaded from an unexpected source
Severity: Low

## Variation 2: Common third-party software name masquerading with uncommon characteristics by actor with uncommon characteristics

Name: Common third-party software name masquerading with uncommon characteristics by actor with uncommon characteristics
Severity: Low
