# Suspicious brand affiliation detected

ID: analytics/suspicious-brand-affiliation-detected
Severity: Informational
Type: analytics_bioc
MITRE: Social Engineering: Impersonation (T1684.001)
Tactics: Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Brand Impersonation

The sender's name or address suggests association with a recognized brand, but the email address doesn't match established patterns for that brand.

## Goal

Trick the user on clicking the link, while avoiding detection.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
