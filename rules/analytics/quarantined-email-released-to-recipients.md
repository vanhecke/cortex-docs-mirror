# Quarantined email released to recipients

ID: analytics/quarantined-email-released-to-recipients
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Released From Quarantine

This message was previously quarantined by vendor and has now been released and delivered to the intended recipients.

## Goal

Achieve financial gain, distribute malware, or phish for sensitive information through mass unsolicited emails.

## Response

Examine email headers to trace origins and check for signs of spoofing. Analyze the email content for spam indicators like suspicious links and aggressive marketing language. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: Repeated quarantine releases to mailbox from previously quarantined sender

Name: Repeated quarantine releases to mailbox from previously quarantined sender
Severity: Low
Description: This message was previously quarantined by vendor and later released and delivered to the intended recipients, while the mailbox has received multiple quarantined messages and the sender has been quarantined several times over the past 30 days.

## Variation 2: Repeated quarantine releases from previously quarantined sender

Name: Repeated quarantine releases from previously quarantined sender
Severity: Low
Description: This message was previously quarantined by vendor and later released and delivered to the intended recipients, while the sender has been quarantined multiple times over the past 30 days.

## Variation 3: Repeated quarantine-released emails received by mailbox

Name: Repeated quarantine-released emails received by mailbox
Severity: Low
Description: This mailbox has repeatedly received messages over the past 30 days that were quarantined by vendor and later released and delivered to the recipient.
