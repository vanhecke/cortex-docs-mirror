# Suspicious Unicode character detected in email
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Masquerading (T1036); Social Engineering: Impersonation (T1684.001)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Evasion, Phishing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-unicode-character-detected-in-email

## Description

Unicode characters can be used for obfuscation, allowing malicious actors to disguise harmful intent, URLs or attachments By embedding non-printing Unicode characters, attackers can bypass security filters and evade detection mechanisms Such characters may also be used for phishing attempts that appear legitimate to both users and security systems.

## Attacker's goals

Embedding suspicious Unicode characters in the email to appear legitimate, evade security filters and bypass detection mechanisms.

## Investigative actions

Check the email address for any unusual spellings, missing letters, or unknown domains. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### Phishing terms obfuscation using Unicode characters detected in email
Sev: Low

### Words obfuscation using Unicode characters detected in email

### Multiple suspicious Unicode characters detected in email
