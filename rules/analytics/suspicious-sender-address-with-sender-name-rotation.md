# Suspicious sender address with sender name rotation

ID: analytics/suspicious-sender-address-with-sender-name-rotation
Severity: Informational
Type: analytics
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Phishing

A single sender address was observed over a short time period with many distinct sender names. This pattern of sender name rotation under a single sender address is uncommon and may suggest automated sending behavior.

## Goal

Impersonate a trusted identity by reusing a stable address while rotating the sender name, making detection harder.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: Suspicious sender address with high-volume sender name rotation

Name: Suspicious sender address with high-volume sender name rotation
Severity: Low
Description: A single sender address was observed over a short time period with numerous amount of distinct sender names. This pattern of massive sender name rotation under a single sender address is uncommon and highly suggests automated sending behavior.
