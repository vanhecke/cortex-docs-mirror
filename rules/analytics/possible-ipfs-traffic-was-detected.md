# Possible IPFS traffic was detected
Sev: Informational
Tactic: Exfiltration (TA0010); Initial Access (TA0001)
Tech: Exfiltration Over Alternative Protocol (T1048); Phishing (T1566)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-ipfs-traffic-was-detected

## Description

The host attempted to access other nodes in an IPFS manner.

## Attacker's goals

IPFS access may expose your organization to new malware or allow attackers/ malicious insiders to exfiltrate data.

## Investigative actions

Check the host for IPFS client software. Examine the client's network traffic for uploaded or downloaded file hashes.
