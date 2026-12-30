# SAAS - Email was reported by the user or administrator as a phishing attempt

ID: analytics/saas-email-was-reported-by-the-user-or-administrator-as-a-phishing-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Office 365 Audit
Modules: Email

An email reported by the user or administrator as a phishing attempt has been detected.

## Goal

Trick the user into interacting with a malicious email by disguising it as legitimate, potentially leading to credential theft, malware infection, or data exfiltration.

## Response

Analyze the sender's IP address and domain reputation. Check if the sender has appeared in other logs or alerts across the organization. Review any URLs or attachments for signs of phishing, malware, or command-and-control communication. Correlate user actions (e.g., link clicks, file downloads) to assess potential compromise. Determine whether similar emails were sent to other users to identify a broader campaign.

## Variation 1: SAAS - Phishing report with suspicious verdict on internal domain sender

Name: SAAS - Phishing report with suspicious verdict on internal domain sender
Severity: Low
Description: An email with an internal sender domain was reported as a phishing attempt.This may indicate either a compromised internal account or an external attacker impersonating an internal user.

## Variation 2: SAAS - Phishing report with with suspicious verdict

Name: SAAS - Phishing report with with suspicious verdict
Severity: Low
Description: An email with a Malware/Block verdict reported by the user or administrator has been detected.
