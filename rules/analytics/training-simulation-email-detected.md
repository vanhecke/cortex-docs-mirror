# Training simulation email detected
Sev: Low
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Phishing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/training-simulation-email-detected

## Description

This email was flagged as part of a training simulation.

## Attacker's goals

Impersonate internal users or familiar individuals and trick them into clicking on malicious links or attachments.

## Investigative actions

Check the email address for any unusual spellings. Examine the sender's IP address and reputation. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
