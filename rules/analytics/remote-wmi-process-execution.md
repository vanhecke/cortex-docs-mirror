# Remote WMI process execution
Sev: Medium
Tactic: Lateral Movement (TA0008)
Tech: Remote Services (T1021); Remote Services: Windows Remote Management (T1021.006)
ReqData: XDR Agent
Tags: Impacket Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Days
src: analytics-alerts/alerts-by-name/remote-wmi-process-execution

## Description

A host that rarely initiates WMI to other remote hosts triggered a remote process execution by using WMI RPC.

## Attacker's goals

Perform lateral movement to new hosts to expand the foothold within a network.

## Investigative actions

Investigate the processes being spawned on the host for malicious activities. Correlate the RPC call from the source host and understand which process or software initiated it.

## Variations (fields that differ from the rule above)

### Suspicious remote WMI process execution
Sev: High

**Description:**
A host that rarely initiates WMI to other remote hosts triggered a suspicious remote process execution by using WMI RPC.
