# Regsvr32 may have run uncommon or untrusted code

ID: analytics/regsvr32-may-have-run-uncommon-or-untrusted-code
Severity: Informational
Type: analytics_bioc
MITRE: System Binary Proxy Execution: Regsvr32 (T1218.010)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

Regsvr32 may be used to run arbitrary code by passing it's path as a parameter.

## Goal

Proxy execution of arbitrary code or remote scriptlets via a Microsoft-signed binary.

## Response

Inspect the URL/scriptlet referenced by the '/i' parameter. Verify whether scrobj.dll (COM scriptlet) was loaded.* Check if the remote location is known to be malicious.* Investigate the process execution chain leading to this event.* Investigate all actions triggered by Regsvr32.

## Variation 1: Regsvr32 may have run code from an uncommon remote location

Name: Regsvr32 may have run code from an uncommon remote location
Severity: High
Description: Regsvr32 may be used to run arbitrary code by passing it's path as a parameter. The code may also be hosted on an uncommon remote location.

## Variation 2: Regsvr32 may have loaded a scriptlet from an uncommon location

Name: Regsvr32 may have loaded a scriptlet from an uncommon location
Severity: Medium
Description: Regsvr32 may be used to run arbitrary code by passing it's path as a parameter. The code is a scriptlet loaded from an uncommon location.

## Variation 3: Regsvr32 may have run code from an uncommon local path

Name: Regsvr32 may have run code from an uncommon local path
Severity: Low
Description: Regsvr32 may be used to run arbitrary code by passing it's path as a parameter. The code may also be loaded from a rare path.
