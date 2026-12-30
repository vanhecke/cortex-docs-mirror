# System information discovery via psinfo.exe

ID: analytics/system-information-discovery-via-psinfo-exe
Severity: Low
Type: analytics_bioc
MITRE: System Information Discovery (T1082)
Tactics: Discovery (TA0007)
Data sources: XDR Agent

Using psinfo.exe, the attacker can gather information about the network, and gain an in-depth understanding of which devices are relevant to attack.

## Goal

Collect information about the host, network and user configuration for lateral movement and privilege escalation.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Verify that this isn't sanctioned IT activity. Look for other hosts executing similar commands.
