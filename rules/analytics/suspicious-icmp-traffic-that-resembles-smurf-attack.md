# Suspicious ICMP traffic that resembles smurf attack
Sev: Low
Tactic: Impact (TA0040)
Tech: Endpoint Denial of Service: Service Exhaustion Flood (T1499.002); Network Denial of Service (T1498)
ReqData: XDR Agent
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-icmp-traffic-that-resembles-smurf-attack

## Description

ICMP smurf attack was used.

## Attacker's goals

Attempt to perform a denial-of-service attack by network exhaustion.

## Investigative actions

Check if the ICMP message to broadcast was used for a legitimate reason. If not, check for denial-of-service impact on the subnet.
