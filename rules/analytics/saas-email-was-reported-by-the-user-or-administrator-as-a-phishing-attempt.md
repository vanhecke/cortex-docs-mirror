# SAAS - Email was reported by the user or administrator as a phishing attempt
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Office 365 Audit
DetMods: Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/saas-email-was-reported-by-the-user-or-administrator-as-a-phishing-attempt

## Description

An email reported by the user or administrator as a phishing attempt has been detected.

## Attacker's goals

Trick the user into interacting with a malicious email by disguising it as legitimate, potentially leading to credential theft, malware infection, or data exfiltration.

## Investigative actions

Analyze the sender's IP address and domain reputation. Check if the sender has appeared in other logs or alerts across the organization. Review any URLs or attachments for signs of phishing, malware, or command-and-control communication. Correlate user actions (e.g., link clicks, file downloads) to assess potential compromise. Determine whether similar emails were sent to other users to identify a broader campaign.

## Variations (fields that differ from the rule above)

### SAAS - Phishing report with suspicious verdict on internal domain sender
Sev: Low

**Description:**
An email with an internal sender domain was reported as a phishing attempt.This may indicate either a compromised internal account or an external attacker impersonating an internal user.

### SAAS - Phishing report with with suspicious verdict
Sev: Low

**Description:**
An email with a Malware/Block verdict reported by the user or administrator has been detected.
