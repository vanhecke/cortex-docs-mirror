# Suspicious Unicode character detected in email

ID: analytics/suspicious-unicode-character-detected-in-email
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading (T1036), Social Engineering: Impersonation (T1684.001)
Tactics: Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Evasion, Phishing

Unicode characters can be used for obfuscation, allowing malicious actors to disguise harmful intent, URLs or attachments By embedding non-printing Unicode characters, attackers can bypass security filters and evade detection mechanisms Such characters may also be used for phishing attempts that appear legitimate to both users and security systems.

## Goal

Embedding suspicious Unicode characters in the email to appear legitimate, evade security filters and bypass detection mechanisms.

## Response

Check the email address for any unusual spellings, missing letters, or unknown domains. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: Phishing terms obfuscation using Unicode characters detected in email

Name: Phishing terms obfuscation using Unicode characters detected in email
Severity: Low

## Variation 2: Words obfuscation using Unicode characters detected in email

Name: Words obfuscation using Unicode characters detected in email

## Variation 3: Multiple suspicious Unicode characters detected in email

Name: Multiple suspicious Unicode characters detected in email
