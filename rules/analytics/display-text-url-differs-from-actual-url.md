# Display text URL differs from actual URL

ID: analytics/display-text-url-differs-from-actual-url
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566)
Tactics: Initial Access (TA0001)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Malicious URLs

An email contains a hyperlink whose display text shows a URL different from the actual destination URL.

## Goal

Deceive recipients into trusting a visible URL while redirecting them to a different destination, often for phishing, credential harvesting, or malware delivery.

## Response

Review the display text URL and the actual destination URL. Verify the reputation and legitimacy of the destination domain. Check whether the sender or domain is known or trusted within the organization.
