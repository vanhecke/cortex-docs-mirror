# Possible IPFS traffic was detected

ID: analytics/possible-ipfs-traffic-was-detected
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Alternative Protocol (T1048), Phishing (T1566)
Tactics: Exfiltration (TA0010), Initial Access (TA0001)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent

The host attempted to access other nodes in an IPFS manner.

## Goal

IPFS access may expose your organization to new malware or allow attackers/ malicious insiders to exfiltrate data.

## Response

Check the host for IPFS client software. Examine the client's network traffic for uploaded or downloaded file hashes.
