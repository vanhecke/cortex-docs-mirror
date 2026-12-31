# WebDAV drive mounted from net.exe over HTTPS
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Alternative Protocol (T1048)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/webdav-drive-mounted-from-net-exe-over-https

## Description

Attackers may mount a WebDAV drive over HTTPS to upload files to and download files from a compromised machine.

## Attacker's goals

Attackers might use WebDAV as a C&C or exfiltration channel to evade detection and firewall rules.

## Investigative actions

Check whether the initiator process is benign or normal for the host and/or user performing it. Check whether additional malicious commands were executed from the same process.
