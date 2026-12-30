# Initial person-to-person email contact

ID: analytics/initial-person-to-person-email-contact
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Phishing

Identifies when a sender initiates contact with individuals with no prior history of interaction in the last 30 days.

## Goal

Trick the user on clicking the link, while avoiding detection.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments/links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
