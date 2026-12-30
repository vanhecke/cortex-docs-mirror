# Email attachment with Right-to-Left Override Unicode character

ID: analytics/email-attachment-with-right-to-left-override-unicode-character
Severity: Low
Type: analytics_bioc
MITRE: Masquerading: Masquerade File Type (T1036.008), User Execution (T1204)
Tactics: Stealth (TA0005), Execution (TA0002)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Evasion

The email message contains an attachment with a hidden Right-to-Left Override Unicode character.

## Goal

Bypass security filters and deliver malicious content to users Mislead recipients into opening a malicious file by obscuring its true nature Deploy malicious attachments through emails to compromise systems, gain unauthorized access, or facilitate cyber threats.

## Response

Carefully analyze attachments for any indications of suspicious or malicious behavior. Scrutinize the attachments for any suspicious indications. Confirm whether the attachments were successfully delivered to the recipient's mailbox. If the attachments were delivered successfully, verify whether the recipient downloaded them.
