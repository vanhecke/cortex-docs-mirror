# Suspicious ICMP traffic that resembles smurf attack

ID: analytics/suspicious-icmp-traffic-that-resembles-smurf-attack
Severity: Low
Type: analytics
MITRE: Endpoint Denial of Service: Service Exhaustion Flood (T1499.002), Network Denial of Service (T1498)
Tactics: Impact (TA0040)
Data sources: XDR Agent

ICMP smurf attack was used.

## Goal

Attempt to perform a denial-of-service attack by network exhaustion.

## Response

Check if the ICMP message to broadcast was used for a legitimate reason. If not, check for denial-of-service impact on the subnet.
