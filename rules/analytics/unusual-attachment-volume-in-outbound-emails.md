# Unusual attachment volume in outbound emails
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Alternative Protocol (T1048)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Exfiltration
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/unusual-attachment-volume-in-outbound-emails

## Description

Numerous emails with substantial attachments sent by an internal sender to one or more external recipients within a short timeframe.

## Attacker's goals

Extracting valuable information outside the company. Bypass Data Loss Prevention (DLP) by splitting data across multiple emails.

## Investigative actions

Check the content of the email that was sent. Review the external recipient address and assess its reputation. Review past emails sent from this mailbox for any suspicious activity. Check for unusual emails sent to this recipient's address. Monitor further action taken, such as accessing to private keys, API tokens and sensitive data.

## Variations (fields that differ from the rule above)

### Unusual attachment volume in outbound emails to a single external recipient

**Description:**
Numerous emails with substantial attachments sent by internal sender to one external recipient within a short timeframe.

### Unusual attachment amount and size in outbound emails
