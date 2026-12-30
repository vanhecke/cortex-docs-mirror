# DKIM Results Lacking Sender Correlation

ID: analytics/dkim-results-lacking-sender-correlation
Severity: Informational
Type: analytics_bioc
MITRE: Social Engineering: Impersonation (T1684.001)
Tactics: Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Spoofing

The email's authentication results have no indication of proper DKIM signing from the email's sender domain. The DKIM signing domain does not match either the from address or the sender address, which may indicate an attempt to spoof or impersonate a legitimate external sender.

## Goal

Impersonate internal users or familiar individuals by sending emails with DKIM signatures from unrelated domains.

## Response

Check the email address for any unusual spellings, missing letters, or unknown domains. Examine the DKIM signing domain and verify if it has any legitimate relationship to the sender. Check if the signing domain is a known email service provider or mailing platform. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
