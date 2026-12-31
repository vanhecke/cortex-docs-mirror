# Uncommon DLL-sideloading from a logical CD-ROM (ISO) device
Sev: Medium
Tactic: Execution (TA0002); Stealth (TA0005)
Tech: Hijack Execution Flow: DLL (T1574.001); User Execution: Malicious File (T1204.002)
ReqData: XDR Agent
Tags: DLL Hijacking Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-dll-sideloading-from-a-logical-cd-rom-iso-device

## Description

A DLL was loaded by an executable from the same folder on a logical CD-ROM device (ISO).

## Attacker's goals

An attacker is attempting to load untrusted code into trusted contexts to avoid detection or escalate privileges.

## Investigative actions

Investigate the loaded module and verify if it is malicious. Check if the disk is a mounted CD-ROM (for example from an ISO file), and if it contains hidden files and folders. Check the content of an 'autorun.inf' or '*.lnk' files if they exist.
