# Remote service start from an uncommon source
Sev: Low
Tactic: Lateral Movement (TA0008); Execution (TA0002)
Tech: Remote Services (T1021); System Services: Service Execution (T1569.002)
ReqData: XDR Agent
Tags: Impacket Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/remote-service-start-from-an-uncommon-source

## Description

A remotely triggered service initiated by a host that rarely triggers services to other remote hosts.

## Attacker's goals

Perform lateral movement to new hosts to expand the foothold within a network.

## Investigative actions

Investigate the service being spawned on the host for malicious activities. Correlate the RPC call from the source host and understand which software initiated it.
