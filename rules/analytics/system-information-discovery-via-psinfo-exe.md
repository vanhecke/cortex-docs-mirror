# System information discovery via psinfo.exe
Sev: Low
Tactic: Discovery (TA0007)
Tech: System Information Discovery (T1082)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 6 Hours
src: analytics-alerts/alerts-by-name/system-information-discovery-via-psinfo-exe

## Description

Using psinfo.exe, the attacker can gather information about the network, and gain an in-depth understanding of which devices are relevant to attack.

## Attacker's goals

Collect information about the host, network and user configuration for lateral movement and privilege escalation.

## Investigative actions

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Verify that this isn't sanctioned IT activity. Look for other hosts executing similar commands.
