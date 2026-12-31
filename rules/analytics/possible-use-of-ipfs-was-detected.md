# Possible use of IPFS was detected
Sev: Informational
Tactic: Exfiltration (TA0010); Initial Access (TA0001)
Tech: Exfiltration Over Alternative Protocol (T1048); Phishing (T1566)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-use-of-ipfs-was-detected

## Description

The host produced traffic consistent with IPFS.

## Attacker's goals

IPFS access may expose your organization to new malware or allow attackers/ malicious insiders to exfiltrate data.

## Investigative actions

Check the host for IPFS client software. Look at the user's website history for IPFS url's and check the content ID (CID) for malicious indicators. Examine the client's network traffic for uploaded or downloaded file hashes.

## Variations (fields that differ from the rule above)

### Possible use of IPFS was detected
