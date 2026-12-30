# SUID/GUID permission discovery

ID: analytics/suid-guid-permission-discovery
Severity: Low
Type: analytics_bioc
MITRE: File and Directory Discovery (T1083)
Tactics: Discovery (TA0007)
Data sources: XDR Agent

Attackers may search for potential to elevate permissions using binaries that have the SUID or GUID bit enabled.

## Goal

Attackers may use GUID/SUID binaries to elevate privileges.

## Response

Check whether additional malicious commands were executed from the same process. Verify if the command-line seems suspicious or contains malicious indicators.
