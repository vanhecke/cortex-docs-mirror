# Sudden spike in outbound email volume

ID: analytics/sudden-spike-in-outbound-email-volume
Severity: Informational
Type: analytics
MITRE: Exfiltration Over Alternative Protocol (T1048), Data Transfer Size Limits (T1030)
Tactics: Exfiltration (TA0010)
Data sources: Microsoft 365 Emails
Modules: Email

Unusual amount of emails sent by an internal sender to one or more external recipients within a short timeframe.

## Goal

Extracting valuable information outside the company. Bypass Data Loss Prevention (DLP) by splitting data across multiple emails.

## Response

Check the content of the email that was sent. Review the external recipient address and assess its reputation. Review past emails sent from this mailbox for any suspicious activity. Check for unusual emails sent to this recipient's address. Monitor further action taken, such as accessing to private keys, API tokens and sensitive data.

## Variation 1: Sudden spike in outbound emails sent to external recipients

Name: Sudden spike in outbound emails sent to external recipients

## Variation 2: Sudden spike in outbound emails sent to internal recipients

Name: Sudden spike in outbound emails sent to internal recipients
