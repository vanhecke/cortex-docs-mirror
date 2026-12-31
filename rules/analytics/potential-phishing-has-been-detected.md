# Potential Phishing has been detected
Sev: Medium
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Okta; OneLogin; PingOne; Microsoft 365 Emails; Office 365 Audit
DetMods: Email
Tags: Phishing
ActP: 14 Days
TestP: 2 Hours
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/potential-phishing-has-been-detected

## Description

This email contains multiple indicators consistent with a phishing attack. The message likely attempts to steal credentials, distribute malware, or trick recipients into performing actions that compromise security through deceptive content or suspicious technical characteristics.

## Attacker's goals

Trick recipients into revealing sensitive information, hijack the organization, or obtain money through deception.

## Investigative actions

Review the email headers and metadata of to identify potential spoofing techniques or unusual routing patterns. Analyze any URLs or attachments in a secure sandbox environment to detect possible malware or phishing attempts. Correlate findings with recent alerts in the SIEM to assess whether similar accumulation patterns are forming. Engage potentially affected users to understand if any actions were taken in response to this email, which could increase the overall risk. Document and escalate findings if the accumulation of warnings suggests a broader phishing campaign.

## Variations (fields that differ from the rule above)

### Potential Brand Impersonation has been detected

**Description:**
This email appears to impersonate a legitimate brand or service provider to deceive recipients. Attackers often mimic trusted companies like banks, cloud services, or popular brands to steal credentials, distribute malware, or conduct fraudulent activities.

### Potential Spear Phishing has been detected

**Description:**
This email represents a targeted spear phishing attack aimed at high-value personnel within your organization. These highly personalized attacks often target executives or privileged users to gain unauthorized access to sensitive systems or information.

### Potential Business Email Compromise has been detected

**Description:**
This email exhibits characteristics of a Business Email Compromise attack, where threat actors impersonate executives or trusted business partners to manipulate recipients into authorizing fraudulent financial transactions or wire transfers.

### Potential Exfiltration has been detected

**Description:**
This outbound email shows suspicious patterns consistent with data exfiltration attempts. The communication may involve unauthorized transmission of sensitive organizational data to external recipients through email channels.
