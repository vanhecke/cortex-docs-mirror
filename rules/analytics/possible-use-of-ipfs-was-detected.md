# Possible use of IPFS was detected

ID: analytics/possible-use-of-ipfs-was-detected
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Alternative Protocol (T1048), Phishing (T1566)
Tactics: Exfiltration (TA0010), Initial Access (TA0001)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent

The host produced traffic consistent with IPFS.

## Goal

IPFS access may expose your organization to new malware or allow attackers/ malicious insiders to exfiltrate data.

## Response

Check the host for IPFS client software. Look at the user's website history for IPFS url's and check the content ID (CID) for malicious indicators. Examine the client's network traffic for uploaded or downloaded file hashes.

## Variation 1: Possible use of IPFS was detected
