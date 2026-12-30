# NGFW: Internal Host Generated Known Malicious Traffic

ID: analytics/ngfw-internal-host-generated-known-malicious-traffic
Severity: Low
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Firewall threat Logs, XDR Agent
Tags: Analytics Enhanced NGFW

An internal host generated network traffic that a firewall anti-spyware signature matched to a known malicious traffic pattern, such as a known malware family, botnet, cryptominer, or offensive-security tool command-and-control channel. This traffic pattern is consistent with a compromised host communicating with attacker infrastructure.

## Goal

Operate malware or an offensive-security tool on an internal host and communicate with attacker-controlled command-and-control infrastructure to receive instructions, exfiltrate data, or take inventory of compromised machines.

## Response

Identify the process/user on the host that generated the traffic and determine whether it is malicious. Analyze the host for the malware family or offensive-security tool matched by the firewall signature. Look for other endpoints on your network contacting the same destination or matching the same pattern. Check whether the firewall blocked the traffic; unblocked (detected-only) traffic is higher priority.
