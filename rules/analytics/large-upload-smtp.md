# Large Upload (SMTP)

ID: analytics/large-upload-smtp
Severity: Low
Type: analytics
MITRE: Exfiltration Over Alternative Protocol (T1048)
Tactics: Exfiltration (TA0010)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent, Third-Party Firewalls

The endpoint, which is not an internal SMTP server, emailed an excessive amount of data from your network.

## Goal

Transfer data they have stolen from your network to a location that is convenient and useful to him.

## Response

Identify the process/user performing the data transfer to determine if the transfer is sanctioned. Verify that the source is not a mail server. Check if the target address represents a mail service that rarely used in the organization. If so, this might indicate on file exfiltration attempt.

## Variation 1: Large Upload (SMTP)

Severity: Informational
