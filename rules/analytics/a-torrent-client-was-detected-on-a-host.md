# A Torrent client was detected on a host

ID: analytics/a-torrent-client-was-detected-on-a-host
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Alternative Protocol (T1048), Phishing (T1566)
Tactics: Exfiltration (TA0010), Initial Access (TA0001)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent, Third-Party Firewalls

The host produced traffic consistent with the BitTorrent protocol. Torrent usage may expose the organization to malware or enable attackers or malicious insiders to exfiltrate data.

## Goal

Exfiltrate data or as a phishing entry point.

## Response

Check the host for torrent client software. Look at the download's folder for foreign files or Torrent files. Examine the client's network traffic for uploaded or downloaded file hashes.

## Variation 1: A Torrent client was detected on a host
