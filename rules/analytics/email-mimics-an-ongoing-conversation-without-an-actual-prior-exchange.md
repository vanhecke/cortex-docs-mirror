# Email mimics an ongoing conversation without an actual prior exchange
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566); Trusted Relationship (T1199)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Spoofing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/email-mimics-an-ongoing-conversation-without-an-actual-prior-exchange

## Description

An email whose subject line or body presents it as part of an ongoing conversation, such as reply or forward markers or a body written as a continuation of an earlier exchange, although it is the first message in the conversation.

## Attacker's goals

Create the illusion of being part of an existing email conversation to build trust and reduce the target's suspicion, mislead recipients by concealing harmful intents such as phishing or malware distribution.

## Investigative actions

Analyze the full set of email headers to confirm the absence of legitimate References and In-Reply-To headers and verify if the email was altered or forged. Review the subject and body for what makes the email look like a continuation (reply or forward markers, a quoted thread, or references to earlier calls, agreements or messages) and confirm with the recipient whether that prior exchange actually took place. Investigate if the sender's domain is known, flagged, or associated with suspicious activity to detect possible impersonation. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.

## Variations (fields that differ from the rule above)

### AI-powered detection of an email mimicking an ongoing conversation without an actual prior exchange
