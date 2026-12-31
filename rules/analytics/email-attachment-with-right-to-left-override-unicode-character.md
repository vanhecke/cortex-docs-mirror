# Email attachment with Right-to-Left Override Unicode character
Sev: Low
Tactic: Stealth (TA0005); Execution (TA0002)
Tech: Masquerading: Masquerade File Type (T1036.008); User Execution (T1204)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Evasion
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/email-attachment-with-right-to-left-override-unicode-character

## Description

The email message contains an attachment with a hidden Right-to-Left Override Unicode character.

## Attacker's goals

Bypass security filters and deliver malicious content to users Mislead recipients into opening a malicious file by obscuring its true nature Deploy malicious attachments through emails to compromise systems, gain unauthorized access, or facilitate cyber threats.

## Investigative actions

Carefully analyze attachments for any indications of suspicious or malicious behavior. Scrutinize the attachments for any suspicious indications. Confirm whether the attachments were successfully delivered to the recipient's mailbox. If the attachments were delivered successfully, verify whether the recipient downloaded them.
