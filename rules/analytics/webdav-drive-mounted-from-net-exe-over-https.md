# WebDAV drive mounted from net.exe over HTTPS

ID: analytics/webdav-drive-mounted-from-net-exe-over-https
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Alternative Protocol (T1048)
Tactics: Exfiltration (TA0010)
Data sources: XDR Agent

Attackers may mount a WebDAV drive over HTTPS to upload files to and download files from a compromised machine.

## Goal

Attackers might use WebDAV as a C&C or exfiltration channel to evade detection and firewall rules.

## Response

Check whether the initiator process is benign or normal for the host and/or user performing it. Check whether additional malicious commands were executed from the same process.
