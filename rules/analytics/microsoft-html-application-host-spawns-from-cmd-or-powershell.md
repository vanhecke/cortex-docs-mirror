# Microsoft HTML Application Host spawns from CMD or PowerShell

ID: analytics/microsoft-html-application-host-spawns-from-cmd-or-powershell
Severity: Informational
Type: analytics_bioc
MITRE: System Binary Proxy Execution: Mshta (T1218.005)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

Microsoft HTML Application Host is a program whose source code consists of HTML, Dynamic HTML and a few scripting languages compatible with Internet Explorer such as VBScript or JScript. It does not typically spawn from PowerShell or CMD.

## Goal

Execute malicious HTA content via mshta.exe spawned from a command shell.

## Response

Review the command line arguments passed to mshta.exe. Check the parent process (CMD or PowerShell) and its command line. Determine if this is a legitimate use or an attempt to execute malicious HTA content.

## Variation 1: Microsoft HTML Application Host spawns from CMD or PowerShell by an untrusted causality chain

Name: Microsoft HTML Application Host spawns from CMD or PowerShell by an untrusted causality chain
Severity: Low
