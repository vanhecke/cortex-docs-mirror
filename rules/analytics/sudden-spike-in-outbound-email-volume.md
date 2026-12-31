# Sudden spike in outbound email volume
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Alternative Protocol (T1048); Data Transfer Size Limits (T1030)
ReqData: Microsoft 365 Emails
DetMods: Email
ActP: 14 Days
TestP: 1 Hour
DedupP: 2 Hours
src: analytics-alerts/alerts-by-name/sudden-spike-in-outbound-email-volume

## Description

Unusual amount of emails sent by an internal sender to one or more external recipients within a short timeframe.

## Attacker's goals

Extracting valuable information outside the company. Bypass Data Loss Prevention (DLP) by splitting data across multiple emails.

## Investigative actions

Check the content of the email that was sent. Review the external recipient address and assess its reputation. Review past emails sent from this mailbox for any suspicious activity. Check for unusual emails sent to this recipient's address. Monitor further action taken, such as accessing to private keys, API tokens and sensitive data.

## Variations (fields that differ from the rule above)

### Sudden spike in outbound emails sent to external recipients

### Sudden spike in outbound emails sent to internal recipients
