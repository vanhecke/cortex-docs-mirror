# Netcat makes or gets connections

ID: analytics/netcat-makes-or-gets-connections
Severity: High
Type: analytics_bioc
MITRE: Proxy: Multi-hop Proxy (T1090.003)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent

Malicious actors can use Netcat for privilege escalation, remote code execution, data exfiltration and protocol tunneling to evade detection.

## Goal

Establish command and control channel. Propagate in the victim network.

## Response

Verify that the usage of Netcat/Netcat64 is from an authorized personnel and that user has the right to access the remote host.
