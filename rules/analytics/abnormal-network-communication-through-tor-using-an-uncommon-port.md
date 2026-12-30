# Abnormal network communication through TOR using an uncommon port

ID: analytics/abnormal-network-communication-through-tor-using-an-uncommon-port
Severity: Low
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071), Non-Standard Port (T1571)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent

Suspicious connection from a known TOR IP to an uncommon port.

## Goal

Attackers might use TOR IP combined with random ports.to hide C2 inbound communication from inside a host.

## Response

Investigate the network configuration related to the participating port. Investigate processes that were listening to that port.

## Variation 1: Abnormal network communication through TOR using an uncommon port and App-id

Name: Abnormal network communication through TOR using an uncommon port and App-id
Description: Suspicious connection from a known TOR IP to an uncommon port and App-id.

## Variation 2: Abnormal network communication through TOR using a suspicious port

Name: Abnormal network communication through TOR using a suspicious port
Description: Suspicious connection from a known TOR IP to an uncommon potential C2 communication port.
