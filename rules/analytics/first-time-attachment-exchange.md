# First-time attachment exchange

ID: analytics/first-time-attachment-exchange
Severity: Informational
Type: analytics_bioc
MITRE: Phishing: Spearphishing Attachment (T1566.001), User Execution: Malicious File (T1204.002)
Tactics: Initial Access (TA0001), Execution (TA0002)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Phishing

Detects when an attachment is sent between individuals for the first time in 30 days.

## Goal

Trick the user on clicking the link or opening attachments, while avoiding detection.

## Response

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. Scrutinize the attachments for any suspicious indications or malicious content. Check if the attachments have been seen before in the organization. Monitor further actions taken, such as file downloads or execution of attachment content.
