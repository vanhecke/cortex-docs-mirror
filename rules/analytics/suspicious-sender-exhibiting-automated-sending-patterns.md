# Suspicious sender exhibiting automated sending patterns

ID: analytics/suspicious-sender-exhibiting-automated-sending-patterns
Severity: Informational
Type: analytics
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Phishing

Multiple messages from a single sender were observed over a short period, all having the same subject and differing body content. This repetitive pattern may indicate automated or scripted behavior.

## Goal

Trick the user into clicking a link, while avoiding detection.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: Suspicious sender with high-volume automated sending patterns

Name: Suspicious sender with high-volume automated sending patterns
Description: A high volume of messages was observed from a single sender address within a short time period, all sharing the same subject line but containing different body content. This elevated and repetitive pattern may indicate automated or scripted behavior at scale.
