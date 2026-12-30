# AI-powered detection of a suspicious theme and sentiment in an email

ID: analytics/ai-powered-detection-of-a-suspicious-theme-and-sentiment-in-an-email
Severity: Low
Type: analytics_bioc
MITRE: Financial Theft (T1657)
Tactics: Impact (TA0040)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Phishing

AI analysis of the email's body found a theme and sentiment that may indicate a malicious attempt, and that the sender does not usually use, neither across the organization nor with this mailbox.

## Goal

Trick recipients into revealing sensitive information, hijack the organization, or obtain money through deception.

## Response

Review the email headers and metadata to identify potential spoofing techniques or unusual routing patterns. Analyze any URLs or attachments in a secure sandbox environment to detect possible malware or phishing attempts. Engage potentially affected users to understand if any actions were taken in response to this email. Document and escalate findings if similar emails suggest a broader phishing campaign.

## Variation 1: AI-powered detection of a suspicious financial theme with an urgent or action driving sentiment in an email

Name: AI-powered detection of a suspicious financial theme with an urgent or action driving sentiment in an email
