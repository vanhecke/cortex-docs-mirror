# Uncommon network connection under an untrusted and newly created causality actor
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Alternative Protocol (T1048)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-network-connection-under-an-untrusted-and-newly-created-causality-actor

## Description

Uncommon network activity was detected from a process running under a newly created and untrusted causality actor. The causality actor is untrusted with a rare hash, and the connection was made to a rare destination. The observed connection pattern is consistent with data exfiltration, command-and-control communication, or covert channel techniques.

## Attacker's goals

The connection pattern observed is consistent with data exfiltration, command-and-control communication, or covert channel techniques an adversary would use to transfer data out of the network.

## Investigative actions

Investigate the causality chain to determine whether this network activity is expected. Cross-reference with the originating process, destination IP/hostname, and any related alerts on the host.

## Variations (fields that differ from the rule above)

### Uncommon network connection from an unsigned process under a newly created and untrusted causality actor
Sev: Low

### Uncommon network connection from a LOLBIN under a newly created and untrusted causality actor
Sev: Low

### Uncommon network connection from a browser running under a newly created and untrusted causality actor
Sev: Low
