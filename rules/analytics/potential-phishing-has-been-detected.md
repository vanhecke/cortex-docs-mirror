# Potential Phishing has been detected

ID: analytics/potential-phishing-has-been-detected
Severity: Medium
Type: analytics
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Okta, OneLogin, PingOne, Microsoft 365 Emails, Office 365 Audit
Modules: Email
Tags: Phishing

This email contains multiple indicators consistent with a phishing attack. The message likely attempts to steal credentials, distribute malware, or trick recipients into performing actions that compromise security through deceptive content or suspicious technical characteristics.

## Goal

Trick recipients into revealing sensitive information, hijack the organization, or obtain money through deception.

## Response

Review the email headers and metadata of to identify potential spoofing techniques or unusual routing patterns. Analyze any URLs or attachments in a secure sandbox environment to detect possible malware or phishing attempts. Correlate findings with recent alerts in the SIEM to assess whether similar accumulation patterns are forming. Engage potentially affected users to understand if any actions were taken in response to this email, which could increase the overall risk. Document and escalate findings if the accumulation of warnings suggests a broader phishing campaign.

## Variation 1: Potential Brand Impersonation has been detected

Name: Potential Brand Impersonation has been detected
Description: This email appears to impersonate a legitimate brand or service provider to deceive recipients. Attackers often mimic trusted companies like banks, cloud services, or popular brands to steal credentials, distribute malware, or conduct fraudulent activities.

## Variation 2: Potential Spear Phishing has been detected

Name: Potential Spear Phishing has been detected
Description: This email represents a targeted spear phishing attack aimed at high-value personnel within your organization. These highly personalized attacks often target executives or privileged users to gain unauthorized access to sensitive systems or information.

## Variation 3: Potential Business Email Compromise has been detected

Name: Potential Business Email Compromise has been detected
Description: This email exhibits characteristics of a Business Email Compromise attack, where threat actors impersonate executives or trusted business partners to manipulate recipients into authorizing fraudulent financial transactions or wire transfers.

## Variation 4: Potential Exfiltration has been detected

Name: Potential Exfiltration has been detected
Description: This outbound email shows suspicious patterns consistent with data exfiltration attempts. The communication may involve unauthorized transmission of sensitive organizational data to external recipients through email channels.
