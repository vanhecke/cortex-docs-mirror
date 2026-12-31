# A Torrent client was detected on a host
Sev: Informational
Tactic: Exfiltration (TA0010); Initial Access (TA0001)
Tech: Exfiltration Over Alternative Protocol (T1048); Phishing (T1566)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent; Third-Party Firewalls
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-torrent-client-was-detected-on-a-host

## Description

The host produced traffic consistent with the BitTorrent protocol. Torrent usage may expose the organization to malware or enable attackers or malicious insiders to exfiltrate data.

## Attacker's goals

Exfiltrate data or as a phishing entry point.

## Investigative actions

Check the host for torrent client software. Look at the download's folder for foreign files or Torrent files. Examine the client's network traffic for uploaded or downloaded file hashes.

## Variations (fields that differ from the rule above)

### A Torrent client was detected on a host
