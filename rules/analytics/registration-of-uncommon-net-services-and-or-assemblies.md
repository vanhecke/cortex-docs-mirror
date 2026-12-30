# Registration of Uncommon .NET Services and/or Assemblies

ID: analytics/registration-of-uncommon-net-services-and-or-assemblies
Severity: Informational
Type: analytics_bioc
MITRE: System Binary Proxy Execution: Regsvcs/Regasm (T1218.009)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

Regasm.exe and regsvcs.exe are used to register .NET COM assemblies, which are typically located in specific paths, attackers might leverage that to execute code within a Microsoft signed binary.

## Goal

Load untrusted code into a trusted Microsoft context to evade detection.

## Response

Verify if the loaded dll is known to be malicious. Track down which process dropped the library being loaded. Validate if the actions being done by the regasm.exe process are malicious.
