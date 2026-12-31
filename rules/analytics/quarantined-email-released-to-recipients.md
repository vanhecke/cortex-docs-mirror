# Quarantined email released to recipients
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Released From Quarantine
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/quarantined-email-released-to-recipients

## Description

This message was previously quarantined by vendor and has now been released and delivered to the intended recipients.

## Attacker's goals

Achieve financial gain, distribute malware, or phish for sensitive information through mass unsolicited emails.

## Investigative actions

Examine email headers to trace origins and check for signs of spoofing. Analyze the email content for spam indicators like suspicious links and aggressive marketing language. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### Repeated quarantine releases to mailbox from previously quarantined sender
Sev: Low

**Description:**
This message was previously quarantined by vendor and later released and delivered to the intended recipients, while the mailbox has received multiple quarantined messages and the sender has been quarantined several times over the past 30 days.

### Repeated quarantine releases from previously quarantined sender
Sev: Low

**Description:**
This message was previously quarantined by vendor and later released and delivered to the intended recipients, while the sender has been quarantined multiple times over the past 30 days.

### Repeated quarantine-released emails received by mailbox
Sev: Low

**Description:**
This mailbox has repeatedly received messages over the past 30 days that were quarantined by vendor and later released and delivered to the recipient.
