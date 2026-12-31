# Download pattern that resembles Peer to Peer traffic
Sev: Informational
Tactic: Command and Control (TA0011); Initial Access (TA0001)
Tech: Application Layer Protocol (T1071); Non-Standard Port (T1571); Trusted Relationship (T1199); Phishing (T1566)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
ActP: 14 Days
TestP: 30 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/download-pattern-that-resembles-peer-to-peer-traffic

## Description

A possible P2P protocol was spotted from an internal host.

## Attacker's goals

An attacker may use peer-to-peer communication to gain initial access, as a C&C tool, or an exfiltration tool.

## Investigative actions

confirm that the port accessed is a P2P port/ is run by a P2P application. View the downloaded content and determine it's not malicious. Check for large uploads from this host and check for sensitive information that might not be required on the host.
