# Suspicious sending domain with sender address randomization

ID: analytics/suspicious-sending-domain-with-sender-address-randomization
Severity: Informational
Type: analytics
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Phishing

Multiple messages from a single sender domain were observed over a short period, each using a unique sender address. This per-message sender randomization is uncommon for legitimate senders and suggests automated behavior.

## Goal

Trick the user into clicking a link, while avoiding detection.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: High-volume sender domain with per-message sender randomization

Name: High-volume sender domain with per-message sender randomization
Description: A high volume of emails was observed from a single sending domain over a short time period, each using a unique sender address. This high volume per-message sender randomization is uncommon for legitimate senders and suggests automated behavior.
