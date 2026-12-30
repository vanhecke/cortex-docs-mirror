# Potential spoofing of internal domain spotted

ID: analytics/potential-spoofing-of-internal-domain-spotted
Severity: Informational
Type: analytics_bioc
MITRE: Phishing (T1566), Social Engineering: Impersonation (T1684.001)
Tactics: Initial Access (TA0001), Stealth (TA0005)
Data sources: Microsoft 365 Emails
Modules: Email
Tags: Employee Impersonation, Spear Phishing

An external sender is possibly impersonating an employee by spoofing the company's internal address.

## Goal

Get credentials for internal systems. Executing financial transfers from the company to the attacker's account. Extracting information outside the company. Encrypting critical information and demanding a ransom.

## Response

Check the received header path, especially the sender host. Check DMARC, SPF AND DKIM authentication results. Verify whether the sender's IP address has appeared in different log sources before and its reputation. If the message contains attachments or links, scrutinize them for any suspicious indications. Monitor further actions taken, such as file downloads or access to potentially malicious links.
