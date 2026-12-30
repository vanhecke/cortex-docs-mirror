# Rarely seen sender address in the organization

ID: analytics/rarely-seen-sender-address-in-the-organization
Severity: Informational
Type: analytics_bioc
MITRE: Phishing for Information (T1598), Phishing (T1566)
Tactics: Reconnaissance (TA0043), Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email

An email was received from a sender that has not been observed in the organization in the last 30 days.

## Goal

Aim to steal sensitive information Trick recipients into downloading harmful payloads Aim to gain unauthorized access to the organization's systems.

## Response

Check the email address for any unusual spellings, missing letters, or unknown domains. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
