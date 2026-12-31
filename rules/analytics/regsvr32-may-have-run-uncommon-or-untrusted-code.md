# Regsvr32 may have run uncommon or untrusted code
Sev: Informational
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution: Regsvr32 (T1218.010)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/regsvr32-may-have-run-uncommon-or-untrusted-code

## Description

Regsvr32 may be used to run arbitrary code by passing it's path as a parameter.

## Attacker's goals

Proxy execution of arbitrary code or remote scriptlets via a Microsoft-signed binary.

## Investigative actions

Inspect the URL/scriptlet referenced by the '/i' parameter. Verify whether scrobj.dll (COM scriptlet) was loaded.* Check if the remote location is known to be malicious.* Investigate the process execution chain leading to this event.* Investigate all actions triggered by Regsvr32.

## Variations (fields that differ from the rule above)

### Regsvr32 may have run code from an uncommon remote location
Sev: High

**Description:**
Regsvr32 may be used to run arbitrary code by passing it's path as a parameter. The code may also be hosted on an uncommon remote location.

### Regsvr32 may have loaded a scriptlet from an uncommon location
Sev: Medium

**Description:**
Regsvr32 may be used to run arbitrary code by passing it's path as a parameter. The code is a scriptlet loaded from an uncommon location.

### Regsvr32 may have run code from an uncommon local path
Sev: Low

**Description:**
Regsvr32 may be used to run arbitrary code by passing it's path as a parameter. The code may also be loaded from a rare path.
