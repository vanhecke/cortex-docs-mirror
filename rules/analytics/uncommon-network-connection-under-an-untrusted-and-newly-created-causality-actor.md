# Uncommon network connection under an untrusted and newly created causality actor

ID: analytics/uncommon-network-connection-under-an-untrusted-and-newly-created-causality-actor
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Alternative Protocol (T1048)
Tactics: Exfiltration (TA0010)
Data sources: XDR Agent

Uncommon network activity was detected from a process running under a newly created and untrusted causality actor. The causality actor is untrusted with a rare hash, and the connection was made to a rare destination. The observed connection pattern is consistent with data exfiltration, command-and-control communication, or covert channel techniques.

## Goal

The connection pattern observed is consistent with data exfiltration, command-and-control communication, or covert channel techniques an adversary would use to transfer data out of the network.

## Response

Investigate the causality chain to determine whether this network activity is expected. Cross-reference with the originating process, destination IP/hostname, and any related alerts on the host.

## Variation 1: Uncommon network connection from an unsigned process under a newly created and untrusted causality actor

Name: Uncommon network connection from an unsigned process under a newly created and untrusted causality actor
Severity: Low

## Variation 2: Uncommon network connection from a LOLBIN under a newly created and untrusted causality actor

Name: Uncommon network connection from a LOLBIN under a newly created and untrusted causality actor
Severity: Low

## Variation 3: Uncommon network connection from a browser running under a newly created and untrusted causality actor

Name: Uncommon network connection from a browser running under a newly created and untrusted causality actor
Severity: Low
