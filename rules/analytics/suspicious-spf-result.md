# Suspicious SPF Result

ID: analytics/suspicious-spf-result
Severity: Informational
Type: analytics_bioc
MITRE: Social Engineering: Impersonation (T1684.001)
Tactics: Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Spoofing

The email has a suspicious SPF result of fail, soft fail, or policy, which may indicate a potential domain misconfiguration or spoofing.

## Goal

Impersonate internal users or familiar individuals. Trick users into clicking on malicious links or attachments.

## Response

Check the email address for any unusual spellings. Check the email address for any missing letters. Verify the sender's domain to confirm its legitimacy. Examine the sender's IP address and reputation. Verify the domain's connection to the IP address and investigate the reason SPF didn't pass. Verify whether the sender's IP address has appeared in different log sources before. Verify if the sender's IP address is identifiable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: Internal domain SPF deviation

Name: Internal domain SPF deviation
Description: An email was sent from an internal root domain that has historically passed SPF checks, but returned a suspicious SPF result of fail, soft fail, or policy for the first time in the past 30 days. This deviation may indicate an attempt to spoof or impersonate a trusted internal sender, a tactic commonly associated with BEC and internal phishing. Such a sudden SPF outcome from a typically trusted domain warrants further investigation.

## Variation 2: Known domain SPF deviation

Name: Known domain SPF deviation
Description: An email was sent from a domain that has historically passed SPF checks, but returned a suspicious SPF result of fail, soft fail, or policy for the first time in the past 30 days. This deviation may indicate an attempt to spoof or impersonate a legitimate external sender. Such a sudden SPF outcome from a previously trusted external domain warrants further investigation.
