# Unusual attachment volume in outbound emails

ID: analytics/unusual-attachment-volume-in-outbound-emails
Severity: Informational
Type: analytics
MITRE: Exfiltration Over Alternative Protocol (T1048)
Tactics: Exfiltration (TA0010)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Exfiltration

Numerous emails with substantial attachments sent by an internal sender to one or more external recipients within a short timeframe.

## Goal

Extracting valuable information outside the company. Bypass Data Loss Prevention (DLP) by splitting data across multiple emails.

## Response

Check the content of the email that was sent. Review the external recipient address and assess its reputation. Review past emails sent from this mailbox for any suspicious activity. Check for unusual emails sent to this recipient's address. Monitor further action taken, such as accessing to private keys, API tokens and sensitive data.

## Variation 1: Unusual attachment volume in outbound emails to a single external recipient

Name: Unusual attachment volume in outbound emails to a single external recipient
Description: Numerous emails with substantial attachments sent by internal sender to one external recipient within a short timeframe.

## Variation 2: Unusual attachment amount and size in outbound emails

Name: Unusual attachment amount and size in outbound emails
