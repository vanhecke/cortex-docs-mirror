# Remote service command execution from an uncommon source

ID: analytics/remote-service-command-execution-from-an-uncommon-source
Severity: High
Type: analytics_bioc
MITRE: Remote Services (T1021), System Services: Service Execution (T1569.002)
Tactics: Lateral Movement (TA0008), Execution (TA0002)
Data sources: XDR Agent
Tags: Impacket Analytics

A remotely triggered service initiated a command execution by a host that rarely triggers services to other remote hosts.

## Goal

Perform lateral movement to new hosts to expand the foothold within a network.

## Response

Investigate the processes being spawned on the host for malicious activities. Correlate the RPC call from the source host and understand which software initiated it.
