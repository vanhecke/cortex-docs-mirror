# An uncommon executable was remotely written over SMB to an uncommon destination

ID: analytics/an-uncommon-executable-was-remotely-written-over-smb-to-an-uncommon-destination
Severity: Low
Type: analytics_bioc
MITRE: Remote Services: SMB/Windows Admin Shares (T1021.002)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An uncommon executable was remotely written over SMB to a destination, which was not involved in significant similar activity during last month.

## Goal

Transfer tools as part of lateral movement activity across the network.

## Response

Verify if the shared file is malicious. Investigate if the file was executed on the host. Check the remote SMB client for other suspicious activities.

## Variation 1: An uncommon executable was remotely written over SMB to a highly suspicious destination

Name: An uncommon executable was remotely written over SMB to a highly suspicious destination
Severity: High
Description: An uncommon executable was remotely written over SMB to a highly suspicious destination, which was not involved in significant similar activity during last month.

## Variation 2: An uncommon executable with SCR extension was remotely written over SMB to an uncommon destination

Name: An uncommon executable with SCR extension was remotely written over SMB to an uncommon destination
Severity: Medium
Description: An uncommon executable with SCR extension was remotely written over SMB to a destination, which was not involved in significant similar activity during last month.
Goal: Transfer tools as part of lateral movement activity across the network, leveraging lesser known PE extension to masquerade a malicious file.
Response: Verify if the shared file is malicious. Investigate if the file was executed on the host. Check the remote SMB client for other suspicious activities. Verify whether or not the executable file is a genuine screensaver, possibly by detonating it in a controlled environment.

## Variation 3: PsExec remote service component was remotely written over SMB to an uncommon destination

Name: PsExec remote service component was remotely written over SMB to an uncommon destination
Description: PsExec remote service component was remotely written over SMB to a destination, which was not involved in significant similar activity during last month.
Response: Verify if the shared file is malicious. Investigate if the file was executed on the host. Check the remote SMB client for other suspicious activities. Verify whether this is part of authorized activity or not as PsExec can be used for both benign and malicious purposes.
