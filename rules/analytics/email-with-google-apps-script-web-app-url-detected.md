# Email with Google Apps Script web app URL detected

ID: analytics/email-with-google-apps-script-web-app-url-detected
Severity: Informational
Type: analytics_bioc
MITRE: Phishing: Spearphishing Link (T1566.002), User Execution (T1204)
Tactics: Initial Access (TA0001), Execution (TA0002)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Phishing

A Google Apps Script web application URL was detected in the email body. While Google Apps Script web app URLs can be used for legitimate business workflows, they are relatively uncommon in emails. Attackers may abuse these URLs to host phishing pages, collect sensitive information, or redirect recipients to malicious or deceptive websites.

## Goal

Attackers abuse Google Apps Script's trusted hosting to serve phishing pages, harvest credentials, or redirect victims to malicious destinations while evading reputation-based email filters.

## Response

Examine the sender's IP address and reputation. Manually inspect the Apps Script endpoint content (in a safe environment) to determine whether it renders a phishing page, a redirect, or benign content. Verify whether the sender has legitimate business reason to share Apps Script links with the recipient. Monitor further actions taken by the recipient, such as credential entry or downstream navigation.
