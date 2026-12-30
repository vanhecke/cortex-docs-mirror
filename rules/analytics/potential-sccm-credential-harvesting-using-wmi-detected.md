# Potential SCCM credential harvesting using WMI detected

ID: analytics/potential-sccm-credential-harvesting-using-wmi-detected
Severity: Low
Type: analytics_bioc
MITRE: Windows Management Instrumentation (T1047), Unsecured Credentials (T1552)
Tactics: Execution (TA0002), Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Microsoft SCCM Analytics

Attackers or malware may use WMI queries to obtain domain credentials that are used by the SCCM.

## Goal

Obtain credentials used by the SCCM service.

## Response

Examine the process that executed the WMI query and the CGO and verify that the processes are from a trusted source. Inspect the system for malicious activity that is related to that process.

## Variation 1: Potential SCCM credential harvesting using WMI detected from a remote machine

Name: Potential SCCM credential harvesting using WMI detected from a remote machine
Severity: Medium

## Variation 2: Potential SCCM inventory query using WMI detected

Name: Potential SCCM inventory query using WMI detected

## Variation 3: Potential Enumeration of SCCM User, Device, and Deployment Data via WMI

Name: Potential Enumeration of SCCM User, Device, and Deployment Data via WMI
