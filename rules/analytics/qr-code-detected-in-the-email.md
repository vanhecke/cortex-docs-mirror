# QR code detected in the email

ID: analytics/qr-code-detected-in-the-email
Severity: Informational
Type: analytics_bioc
MITRE: Phishing: Spearphishing Link (T1566.002)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: QR Code

An email containing a QR code has been detected.

## Goal

Trick the user into scanning a QR code, leading them to a malicious URL to extract information or gain access to the network.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
