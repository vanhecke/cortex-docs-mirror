# Execution of dllhost.exe with an empty command line
Sev: Low
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution (T1218)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/execution-of-dllhost-exe-with-an-empty-command-line

## Description

The process dllhost.exe was executed with an empty command line. This behavior is suspicious, and may be caused by a malicious actor using 'Image File Execution Options' in the registry to evade detection.

## Attacker's goals

Evade detection when running suspicious commands.

## Investigative actions

Check if an entry for dllhost.exe was added in the registry, under HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options.

## Variations (fields that differ from the rule above)

### Execution of unsigned dllhost from a non-typical path with empty command line
Sev: High
Tech: Masquerading: Masquerade Task or Service (T1036.004)

**Description:**
An unsigned process was executed with the name dllhost.exe from a non-typical path, this behavior is suspicious and maybe performed by a malicious actor in an attempt to hide their actions.

**Attacker's goals:**
Evade detection when performing suspicious actions.

**Investigative actions:**
Review actions performed by the executed process and the causality owner, and check if they are suspicious.

### Globally uncommon execution of dllhost.exe with an empty command line
