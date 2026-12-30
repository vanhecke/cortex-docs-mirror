# Email containing a link with an IP address convention was detected

ID: analytics/email-containing-a-link-with-an-ip-address-convention-was-detected
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading (T1036), User Execution (T1204)
Tactics: Stealth (TA0005), Execution (TA0002)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Malicious URLs

A link with IP address convention was detected within the email body.

## Goal

Trick the user into clicking the link, while avoiding detection.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
