# Email was received from an unknown address using a public provider domain
Sev: Informational
Tactic: Reconnaissance (TA0043); Initial Access (TA0001)
Tech: Phishing for Information (T1598); Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/email-was-received-from-an-unknown-address-using-a-public-provider-domain

## Description

The email was received from an unknown address, that was seen for the first time in the organization in the past month, and registered under a public provider.

## Attacker's goals

Aim to steal sensitive information Trick recipients into downloading harmful payloads Aim to gain unauthorized access to the organization's systems.

## Investigative actions

Check the email address for any unusual spellings, missing letters, or unknown domains. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
