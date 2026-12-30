# Email with URL shortener detected

ID: analytics/email-with-url-shortener-detected
Severity: Informational
Type: analytics_bioc
MITRE: Hide Artifacts (T1564)
Tactics: Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Malicious URLs

A URL shortener was detected in the email body.

## Goal

Attackers use URL shorteners to hide the true destination of a link, making it easier to trick recipients into clicking on it.

## Response

Examine the sender's IP ֿֿaddress and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
