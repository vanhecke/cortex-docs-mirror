# Email authentication is enabled to prevent email spoofing and phishing
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT; MICROSOFT_TEAMS_TENANT; MONGODB_ATLAS_ORGANIZATION; SALESFORCE_ORGANIZATION; ZENDESK_INSTANCE
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/email-authentication-is-enabled-to-prevent-email-spoofing-and-phishing

## Description

Implement Domain-based Message Authentication Reporting and Conformance (DMARC) email authentication for all apps that send email. DMARC allows you to set policies on how to handle unauthorized use of email domains (for example, to reject or quarantine the email), thereby preventing the domain from being used for email-based attacks, such as phishing and email spoofing.

## Remediation

Microsoft 365: Microsoft Outlook Tenant - Please follow steps below to remediate violation for : Turn off SMTP AUTH protocol for your organization, Please follow steps below to remediate violation for : Enable reply-all storm protection, Please follow steps below to remediate violation for : Minimum number of recipients, Please follow steps below to remediate violation for : Minimum number of reply-alls, Please follow steps below to remediate violation for : Honor DMARC record policy when the message is detected as spoof Microsoft Teams Tenant - Please follow steps below to remediate violation for : Users can send emails to a channel email address, Please follow steps below to remediate violation for : Accept channel email from these SMTP domains MongoDB Atlas: MongoDB Atlas Organization - Please follow steps below to remediate violation for : Atlas Security Contact Information Salesforce: Salesforce Organization - Please follow steps below to remediate violation for : Compliance BCC Email, Please follow steps below to remediate violation for : Manage DKIM Keys Zendesk: Zendesk Instance - Please follow steps below to remediate violation for : Send Email via Gmail, Please follow steps below to remediate violation for : Accept Wildcard Emails, Please follow steps below to remediate violation for : Authenticate Emails with SPF, DKIM, and DMARC, Please follow steps below to remediate violation for : Custom Domain for DKIM, Please follow steps below to remediate violation for : Make Email Comments from CCed End Users Public
