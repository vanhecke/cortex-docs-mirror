# Uncommon DLL-sideloading from a logical CD-ROM (ISO) device

ID: analytics/uncommon-dll-sideloading-from-a-logical-cd-rom-iso-device
Severity: Medium
Type: analytics_bioc
MITRE: Hijack Execution Flow: DLL (T1574.001), User Execution: Malicious File (T1204.002)
Tactics: Execution (TA0002), Stealth (TA0005)
Data sources: XDR Agent
Tags: DLL Hijacking Analytics

A DLL was loaded by an executable from the same folder on a logical CD-ROM device (ISO).

## Goal

An attacker is attempting to load untrusted code into trusted contexts to avoid detection or escalate privileges.

## Response

Investigate the loaded module and verify if it is malicious. Check if the disk is a mounted CD-ROM (for example from an ISO file), and if it contains hidden files and folders. Check the content of an 'autorun.inf' or '*.lnk' files if they exist.
