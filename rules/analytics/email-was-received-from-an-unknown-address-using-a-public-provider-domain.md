# Email was received from an unknown address using a public provider domain

ID: analytics/email-was-received-from-an-unknown-address-using-a-public-provider-domain
Severity: Informational
Type: analytics_bioc
MITRE: Phishing for Information (T1598), Phishing (T1566)
Tactics: Reconnaissance (TA0043), Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email

The email was received from an unknown address, that was seen for the first time in the organization in the past month, and registered under a public provider.

## Goal

Aim to steal sensitive information Trick recipients into downloading harmful payloads Aim to gain unauthorized access to the organization's systems.

## Response

Check the email address for any unusual spellings, missing letters, or unknown domains. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
