# High-volume resent emails from various sources

ID: analytics/high-volume-resent-emails-from-various-sources
Severity: Informational
Type: analytics
MITRE: Phishing: Spearphishing via Service (T1566.003)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Phishing

A single free email provider account (identified via Resent-From header) was the source of multiple inbound emails with different From address domains. This pattern may point on a resend/redirect campaign where free email accounts are used to relay emails while preserving original From headers and DKIM signatures.

## Goal

Relay phishing emails through compromised free email accounts to bypass SPF/DKIM/DMARC checks. Abuse ARC chain trust to deliver spoofed brand emails as legitimate. Trick recipients into clicking malicious links or disclosing credentials.

## Response

Examine the Resent-From address and check if it is a known compromised account. Review the From domains — are they well-known brands being spoofed? Check the ARC chain and authentication results for pass-to-fail degradation. Verify whether the emails contain suspicious links, attachments, or hidden text. Search for other emails from the same Resent-From address across the organization.

## Variation 1: High-volume resent emails from various sources (massive scale)

Name: High-volume resent emails from various sources (massive scale)
Severity: Low
Description: A large volume of emails from many different From domains was observed, all sharing the same free email provider Resent-From address. This is a strong indicator of a resend/redirect phishing campaign using a compromised free email account.
