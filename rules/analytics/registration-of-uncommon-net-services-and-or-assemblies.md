# Registration of Uncommon .NET Services and/or Assemblies
Sev: Informational
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution: Regsvcs/Regasm (T1218.009)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/registration-of-uncommon-net-services-and-or-assemblies

## Description

Regasm.exe and regsvcs.exe are used to register .NET COM assemblies, which are typically located in specific paths, attackers might leverage that to execute code within a Microsoft signed binary.

## Attacker's goals

Load untrusted code into a trusted Microsoft context to evade detection.

## Investigative actions

Verify if the loaded dll is known to be malicious. Track down which process dropped the library being loaded. Validate if the actions being done by the regasm.exe process are malicious.
