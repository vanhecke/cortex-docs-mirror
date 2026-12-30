# Large Upload (FTP)

ID: analytics/large-upload-ftp
Severity: Low
Type: analytics
MITRE: Exfiltration Over Alternative Protocol (T1048)
Tactics: Exfiltration (TA0010)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent
Tags: NDR FTP Analytics

The endpoint transferred an excessively large amounts of data to a single destination over FTP. Cortex XDR Analytics assumes endpoint traffic towards a specific destination should be about the same over long periods of time. For that reason, Cortex XDR detected this abnormal behavior of a large data upload. An attacker may be exfiltrating data directly to the internet using this protocol.

## Goal

Exfiltrate stolen data from the victim network to an attacker's controllable resource.

## Response

Verify that the source is not an FTP server. If Cortex XDR Analytics has failed to identify the entity as a valid FTP server, this alert is likely to be a false positive. Identify the entity performing the data transfer to determine if the transfer is sanctioned. Use Pathfinder to interrogate the endpoint for suspicious artifacts that are using endpoint processes or loaded modules.

## Variation 1: Large Upload (FTP)

Severity: Informational
