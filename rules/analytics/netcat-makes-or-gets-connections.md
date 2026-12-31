# Netcat makes or gets connections
Sev: High
Tactic: Command and Control (TA0011)
Tech: Proxy: Multi-hop Proxy (T1090.003)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/netcat-makes-or-gets-connections

## Description

Malicious actors can use Netcat for privilege escalation, remote code execution, data exfiltration and protocol tunneling to evade detection.

## Attacker's goals

Establish command and control channel. Propagate in the victim network.

## Investigative actions

Verify that the usage of Netcat/Netcat64 is from an authorized personnel and that user has the right to access the remote host.
