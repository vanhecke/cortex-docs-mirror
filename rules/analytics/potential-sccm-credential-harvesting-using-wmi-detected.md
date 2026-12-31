# Potential SCCM credential harvesting using WMI detected
Sev: Low
Tactic: Execution (TA0002); Credential Access (TA0006)
Tech: Windows Management Instrumentation (T1047); Unsecured Credentials (T1552)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Microsoft SCCM Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/potential-sccm-credential-harvesting-using-wmi-detected

## Description

Attackers or malware may use WMI queries to obtain domain credentials that are used by the SCCM.

## Attacker's goals

Obtain credentials used by the SCCM service.

## Investigative actions

Examine the process that executed the WMI query and the CGO and verify that the processes are from a trusted source. Inspect the system for malicious activity that is related to that process.

## Variations (fields that differ from the rule above)

### Potential SCCM credential harvesting using WMI detected from a remote machine
Sev: Medium

### Potential SCCM inventory query using WMI detected

### Potential Enumeration of SCCM User, Device, and Deployment Data via WMI
