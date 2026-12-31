# Abnormal network communication through TOR using an uncommon port
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071); Non-Standard Port (T1571)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/abnormal-network-communication-through-tor-using-an-uncommon-port

## Description

Suspicious connection from a known TOR IP to an uncommon port.

## Attacker's goals

Attackers might use TOR IP combined with random ports.to hide C2 inbound communication from inside a host.

## Investigative actions

Investigate the network configuration related to the participating port. Investigate processes that were listening to that port.

## Variations (fields that differ from the rule above)

### Abnormal network communication through TOR using an uncommon port and App-id

**Description:**
Suspicious connection from a known TOR IP to an uncommon port and App-id.

### Abnormal network communication through TOR using a suspicious port

**Description:**
Suspicious connection from a known TOR IP to an uncommon potential C2 communication port.
