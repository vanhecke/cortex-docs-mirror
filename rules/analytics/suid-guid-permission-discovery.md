# SUID/GUID permission discovery
Sev: Low
Tactic: Discovery (TA0007)
Tech: File and Directory Discovery (T1083)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suid-guid-permission-discovery

## Description

Attackers may search for potential to elevate permissions using binaries that have the SUID or GUID bit enabled.

## Attacker's goals

Attackers may use GUID/SUID binaries to elevate privileges.

## Investigative actions

Check whether additional malicious commands were executed from the same process. Verify if the command-line seems suspicious or contains malicious indicators.
