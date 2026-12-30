# A process connected to a rare external host

ID: analytics/a-process-connected-to-a-rare-external-host
Severity: Informational
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent

A process connected to an external host name or directly to an IP address, which is rarely connected to from the organization.

## Goal

Beacon to C2 server and/or exfiltrate data.

## Response

Check whether the process was injected or otherwise subverted for malicious use.

## Variation 1: MSBuild process connected to a rare external host

Name: MSBuild process connected to a rare external host
Severity: High
Description: MSBuild normally does not make any network connections. This unusual activity may be malicious since attackers can leverage MSBuild for code execution.
Response: Check if CGO actor process is not code developing tool (IDE) and whether the actor process subverted for malicious use.
MITRE: Trusted Developer Utilities Proxy Execution: MSBuild (T1127.001), Application Layer Protocol (T1071)
Tactics: Stealth (TA0005), Command and Control (TA0011)

## Variation 2: MSBuild process connected to a rare external host

Name: MSBuild process connected to a rare external host
Severity: Medium
Description: MSBuild normally does not make any network connections. This unusual activity may be malicious since attackers can leverage MSBuild for code execution.
Response: Check if CGO actor process is not code developing tool (IDE) and whether the actor process subverted for malicious use.
MITRE: Trusted Developer Utilities Proxy Execution: MSBuild (T1127.001)
Tactics: Stealth (TA0005)

## Variation 3: LOLBIN spawned by an Office executable connected to a rare external host

Name: LOLBIN spawned by an Office executable connected to a rare external host
Severity: High
Description: A LOLBIN run by an Office process connected to an external IP address or host, which is rarely connected to from the organization.

## Variation 4: A curl process connected to a rare external host

Name: A curl process connected to a rare external host

## Variation 5: VSCode extension process connected to a rare external host

Name: VSCode extension process connected to a rare external host
Severity: Low
Description: A VSCode extension connected to an external IP address or host, which is rarely connected to from the organization.

## Variation 6: UNIX LOLBIN process connected to a rare external host

Name: UNIX LOLBIN process connected to a rare external host
Severity: Low
Description: A UNIX LOLBIN connected to an external IP address or host, which is rarely connected to from the organization.
