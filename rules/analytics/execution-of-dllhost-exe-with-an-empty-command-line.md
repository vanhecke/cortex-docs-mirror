# Execution of dllhost.exe with an empty command line

ID: analytics/execution-of-dllhost-exe-with-an-empty-command-line
Severity: Low
Type: analytics_bioc
MITRE: System Binary Proxy Execution (T1218)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

The process dllhost.exe was executed with an empty command line. This behavior is suspicious, and may be caused by a malicious actor using 'Image File Execution Options' in the registry to evade detection.

## Goal

Evade detection when running suspicious commands.

## Response

Check if an entry for dllhost.exe was added in the registry, under HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options.

## Variation 1: Execution of unsigned dllhost from a non-typical path with empty command line

Name: Execution of unsigned dllhost from a non-typical path with empty command line
Severity: High
Description: An unsigned process was executed with the name dllhost.exe from a non-typical path, this behavior is suspicious and maybe performed by a malicious actor in an attempt to hide their actions.
Goal: Evade detection when performing suspicious actions.
Response: Review actions performed by the executed process and the causality owner, and check if they are suspicious.
MITRE: Masquerading: Masquerade Task or Service (T1036.004)

## Variation 2: Globally uncommon execution of dllhost.exe with an empty command line

Name: Globally uncommon execution of dllhost.exe with an empty command line
