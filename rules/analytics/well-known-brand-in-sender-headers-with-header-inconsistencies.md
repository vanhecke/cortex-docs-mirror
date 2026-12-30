# Well-known brand in sender headers with header inconsistencies

ID: analytics/well-known-brand-in-sender-headers-with-header-inconsistencies
Severity: Informational
Type: analytics_bioc
MITRE: Social Engineering: Impersonation (T1684.001)
Tactics: Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Brand Impersonation

Sender headers include a well-known brand with header inconsistencies indicating possible impersonation.

## Goal

Impersonate known legitimate brands or other technological entities to trick recipients into disclosing information or executing malicious code unwillingly.

## Response

Identify the specific emails responsible for the accumulation of these alerts. Review their headers and content for patterns or anomalies. Assess the email's context and attack techniques to determine the potential risk. Review the email headers and metadata of each flagged email to identify potential spoofing techniques or unusual routing patterns. Analyze any URLs or attachments in a secure sandbox environment to detect possible malware or phishing attempts. Engage potentially affected users to understand if any actions were taken in response to these emails, which could increase the overall risk. Document and escalate findings in case this is a broader phenomenon.
