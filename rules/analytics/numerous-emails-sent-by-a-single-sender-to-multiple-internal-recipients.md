# Numerous emails sent by a single sender to multiple internal recipients

ID: analytics/numerous-emails-sent-by-a-single-sender-to-multiple-internal-recipients
Severity: Informational
Type: analytics
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Phishing, Spam

Numerous emails were sent to multiple internal recipients. This may indicate spam or any other malicious attempt.

## Goal

Trick the user into clicking a link, while avoiding detection.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
