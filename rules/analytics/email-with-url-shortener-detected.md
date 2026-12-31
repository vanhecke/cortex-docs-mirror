# Email with URL shortener detected
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Hide Artifacts (T1564)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Malicious URLs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/email-with-url-shortener-detected

## Description

A URL shortener was detected in the email body.

## Attacker's goals

Attackers use URL shorteners to hide the true destination of a link, making it easier to trick recipients into clicking on it.

## Investigative actions

Examine the sender's IP ֿֿaddress and reputation. Verify whether the sender's IP address has appeared in different log sources before, and if it is recognizable. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
