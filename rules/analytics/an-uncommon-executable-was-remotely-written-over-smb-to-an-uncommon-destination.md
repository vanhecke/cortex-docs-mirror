# An uncommon executable was remotely written over SMB to an uncommon destination
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: SMB/Windows Admin Shares (T1021.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-uncommon-executable-was-remotely-written-over-smb-to-an-uncommon-destination

## Description

An uncommon executable was remotely written over SMB to a destination, which was not involved in significant similar activity during last month.

## Attacker's goals

Transfer tools as part of lateral movement activity across the network.

## Investigative actions

Verify if the shared file is malicious. Investigate if the file was executed on the host. Check the remote SMB client for other suspicious activities.

## Variations (fields that differ from the rule above)

### An uncommon executable was remotely written over SMB to a highly suspicious destination
Sev: High

**Description:**
An uncommon executable was remotely written over SMB to a highly suspicious destination, which was not involved in significant similar activity during last month.

### An uncommon executable with SCR extension was remotely written over SMB to an uncommon destination
Sev: Medium

**Description:**
An uncommon executable with SCR extension was remotely written over SMB to a destination, which was not involved in significant similar activity during last month.

**Attacker's goals:**
Transfer tools as part of lateral movement activity across the network, leveraging lesser known PE extension to masquerade a malicious file.

**Investigative actions:**
Verify if the shared file is malicious. Investigate if the file was executed on the host. Check the remote SMB client for other suspicious activities. Verify whether or not the executable file is a genuine screensaver, possibly by detonating it in a controlled environment.

### PsExec remote service component was remotely written over SMB to an uncommon destination

**Description:**
PsExec remote service component was remotely written over SMB to a destination, which was not involved in significant similar activity during last month.

**Investigative actions:**
Verify if the shared file is malicious. Investigate if the file was executed on the host. Check the remote SMB client for other suspicious activities. Verify whether this is part of authorized activity or not as PsExec can be used for both benign and malicious purposes.
