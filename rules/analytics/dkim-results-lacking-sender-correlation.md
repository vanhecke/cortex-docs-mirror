# DKIM Results Lacking Sender Correlation
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Social Engineering: Impersonation (T1684.001)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Spoofing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/dkim-results-lacking-sender-correlation

## Description

The email's authentication results have no indication of proper DKIM signing from the email's sender domain. The DKIM signing domain does not match either the from address or the sender address, which may indicate an attempt to spoof or impersonate a legitimate external sender.

## Attacker's goals

Impersonate internal users or familiar individuals by sending emails with DKIM signatures from unrelated domains.

## Investigative actions

Check the email address for any unusual spellings, missing letters, or unknown domains. Examine the DKIM signing domain and verify if it has any legitimate relationship to the sender. Check if the signing domain is a known email service provider or mailing platform. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
