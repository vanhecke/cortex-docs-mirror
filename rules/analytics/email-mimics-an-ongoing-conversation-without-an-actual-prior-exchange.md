# Email mimics an ongoing conversation without an actual prior exchange

ID: analytics/email-mimics-an-ongoing-conversation-without-an-actual-prior-exchange
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566), Trusted Relationship (T1199)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Spoofing

An email whose subject line or body presents it as part of an ongoing conversation, such as reply or forward markers or a body written as a continuation of an earlier exchange, although it is the first message in the conversation.

## Goal

Create the illusion of being part of an existing email conversation to build trust and reduce the target's suspicion, mislead recipients by concealing harmful intents such as phishing or malware distribution.

## Response

Analyze the full set of email headers to confirm the absence of legitimate References and In-Reply-To headers and verify if the email was altered or forged. Review the subject and body for what makes the email look like a continuation (reply or forward markers, a quoted thread, or references to earlier calls, agreements or messages) and confirm with the recipient whether that prior exchange actually took place. Investigate if the sender's domain is known, flagged, or associated with suspicious activity to detect possible impersonation. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variation 1: AI-powered detection of an email mimicking an ongoing conversation without an actual prior exchange

Name: AI-powered detection of an email mimicking an ongoing conversation without an actual prior exchange
