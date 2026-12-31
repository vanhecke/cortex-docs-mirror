# Potential spoofing of internal domain spotted
Sev: Informational
Tactic: Initial Access (TA0001); Stealth (TA0005)
Tech: Phishing (T1566); Social Engineering: Impersonation (T1684.001)
ReqData: Microsoft 365 Emails
DetMods: Email
Tags: Employee Impersonation, Spear Phishing
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour 30 Minutes
src: analytics-alerts/alerts-by-name/potential-spoofing-of-internal-domain-spotted

## Description

An external sender is possibly impersonating an employee by spoofing the company's internal address.

## Attacker's goals

Get credentials for internal systems. Executing financial transfers from the company to the attacker's account. Extracting information outside the company. Encrypting critical information and demanding a ransom.

## Investigative actions

Check the received header path, especially the sender host. Check DMARC, SPF AND DKIM authentication results. Verify whether the sender's IP address has appeared in different log sources before and its reputation. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
