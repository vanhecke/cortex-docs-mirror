# Microsoft HTML Application Host spawns from CMD or PowerShell
Sev: Informational
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution: Mshta (T1218.005)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/microsoft-html-application-host-spawns-from-cmd-or-powershell

## Description

Microsoft HTML Application Host is a program whose source code consists of HTML, Dynamic HTML and a few scripting languages compatible with Internet Explorer such as VBScript or JScript. It does not typically spawn from PowerShell or CMD.

## Attacker's goals

Execute malicious HTA content via mshta.exe spawned from a command shell.

## Investigative actions

Review the command line arguments passed to mshta.exe. Check the parent process (CMD or PowerShell) and its command line. Determine if this is a legitimate use or an attempt to execute malicious HTA content.

## Variations (fields that differ from the rule above)

### Microsoft HTML Application Host spawns from CMD or PowerShell by an untrusted causality chain
Sev: Low
