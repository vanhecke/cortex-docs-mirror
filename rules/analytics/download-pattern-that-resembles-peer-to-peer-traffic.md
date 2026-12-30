# Download pattern that resembles Peer to Peer traffic

ID: analytics/download-pattern-that-resembles-peer-to-peer-traffic
Severity: Informational
Type: analytics
MITRE: Application Layer Protocol (T1071), Non-Standard Port (T1571), Trusted Relationship (T1199), Phishing (T1566)
Tactics: Command and Control (TA0011), Initial Access (TA0001)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent

A possible P2P protocol was spotted from an internal host.

## Goal

An attacker may use peer-to-peer communication to gain initial access, as a C&C tool, or an exfiltration tool.

## Response

confirm that the port accessed is a P2P port/ is run by a P2P application. View the downloaded content and determine it's not malicious. Check for large uploads from this host and check for sensitive information that might not be required on the host.
