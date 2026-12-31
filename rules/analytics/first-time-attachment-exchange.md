# First-time attachment exchange
Sev: Informational
Tactic: Initial Access (TA0001); Execution (TA0002)
Tech: Phishing: Spearphishing Attachment (T1566.001); User Execution: Malicious File (T1204.002)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Phishing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/first-time-attachment-exchange

## Description

Detects when an attachment is sent between individuals for the first time in 30 days.

## Attacker's goals

Trick the user on clicking the link or opening attachments, while avoiding detection.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. Scrutinize the attachments for any suspicious indications or malicious content. Check if the attachments have been seen before in the organization. Monitor further actions taken, such as file downloads or execution of attachment content.
