# Rare SMTP/S Session

ID: analytics/rare-smtp-s-session
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Alternative Protocol (T1048)
Tactics: Exfiltration (TA0010)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent, Third-Party Firewalls

The Simple Mail Transfer Protocol (SMTP) and its SSL-secured variant SMTPS are used to send email. Attackers can use SMTP/S to exfiltrate data from your network.

## Goal

SMTP and its SSL-secured variant SMTPS are used to send email. Attackers can use SMTP/S to exfiltrate data from your network.

## Response

Check whether the initiator process is benign or normal for the host and/or user performing it. Check whether additional malicious commands were executed from the same process.
