# AI-powered detection of a suspicious theme and sentiment in an email
Sev: Low
Tactic: Impact (TA0040)
Tech: Financial Theft (T1657)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Phishing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/ai-powered-detection-of-a-suspicious-theme-and-sentiment-in-an-email

## Description

AI analysis of the email's body found a theme and sentiment that may indicate a malicious attempt, and that the sender does not usually use, neither across the organization nor with this mailbox.

## Attacker's goals

Trick recipients into revealing sensitive information, hijack the organization, or obtain money through deception.

## Investigative actions

Review the email headers and metadata to identify potential spoofing techniques or unusual routing patterns. Analyze any URLs or attachments in a secure sandbox environment to detect possible malware or phishing attempts. Engage potentially affected users to understand if any actions were taken in response to this email. Document and escalate findings if similar emails suggest a broader phishing campaign.

## Variations (fields that differ from the rule above)

### AI-powered detection of a suspicious financial theme with an urgent or action driving sentiment in an email
