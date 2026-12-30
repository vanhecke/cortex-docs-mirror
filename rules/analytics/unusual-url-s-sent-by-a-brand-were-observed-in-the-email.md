# Unusual URL(s) sent by a brand were observed in the email

ID: analytics/unusual-url-s-sent-by-a-brand-were-observed-in-the-email
Severity: Informational
Type: analytics_bioc
MITRE: Phishing: Spearphishing Link (T1566.002), Social Engineering: Impersonation (T1684.001)
Tactics: Initial Access (TA0001), Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email

A URL that is not usually associated with the brand has been detected.

## Goal

Trick the user into clicking a link while avoiding detection.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
