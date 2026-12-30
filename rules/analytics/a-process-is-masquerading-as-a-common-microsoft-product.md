# A process is masquerading as a common Microsoft product

ID: analytics/a-process-is-masquerading-as-a-common-microsoft-product
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading (T1036)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: EDR Windows Disguised Processes

An attacker might leverage common Microsoft software image names to run malicious processes without being caught.

## Goal

An attacker is attempting to masquerade as a Microsoft software image to execute malicious code.

## Response

Investigate the executed process image and check if it is malicious. Investigate the actor process that executed the process and check if it is malicious.

## Variation 1: An unsigned actor executed masqueraded process which was downloaded from unexpected source

Name: An unsigned actor executed masqueraded process which was downloaded from unexpected source
Severity: High

## Variation 2: An unsigned and rare actor executing masqueraded process with uncommon characteristics

Name: An unsigned and rare actor executing masqueraded process with uncommon characteristics
Severity: High

## Variation 3: A process that was executed by remote causality actor is masquerading as a common Microsoft product

Name: A process that was executed by remote causality actor is masquerading as a common Microsoft product
Severity: Medium

## Variation 4: A process is masquerading as a common Microsoft Lolbin

Name: A process is masquerading as a common Microsoft Lolbin
Severity: Low

## Variation 5: A process running from a commonly abused directory is masquerading as a common Microsoft product

Name: A process running from a commonly abused directory is masquerading as a common Microsoft product
Severity: Low
