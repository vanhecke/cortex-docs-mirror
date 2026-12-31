# QR code detected in the email
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing: Spearphishing Link (T1566.002)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: QR Code
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/qr-code-detected-in-the-email

## Description

An email containing a QR code has been detected.

## Attacker's goals

Trick the user into scanning a QR code, leading them to a malicious URL to extract information or gain access to the network.

## Investigative actions

Examine the sender's IP address and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
