# Email authentication settings are enabled to prevent domain or email spoofing attacks
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: DOCHUB_ORGANIZATION; MICROSOFT_365_TENANT; MICROSOFT_OUTLOOK_TENANT; MICROSOFT_TEAMS_TENANT; OKTA_INSTANCE; SALESFORCE_ORGANIZATION; SERVICENOW_INSTANCE; SPLUNK_INSTANCE; WORKDAY_TENANT; YOUTRACK_INSTANCE
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/email-authentication-settings-are-enabled-to-prevent-domain-or-email-spoofing-attacks

## Description

While many apps send emails to users, it is important to put safeguards in place to ensure that your apps are not subject to domain or email spoofing attacks. To secure email sent from your apps, enable security features such as Sender Policy Framework (SPF) email authentication and sender ID email authentication protocol, and/or Domain-based Message Authentication Reporting and Conformance (DMARC).

## Remediation

Dochub: Dochub Organization - Please follow steps below to remediate violation for : Domain Settings Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Ensure that SPF records are published for all Exchange Domains, Please follow steps below to remediate violation for : Ensure mobile device management policies are required for email profiles - iOS/iPadOS only, Please follow steps below to remediate violation for : Enabled 'email notification delivery for this enterprise is restricted to verified or approved domains' for Github Microsoft Outlook Tenant - Please follow steps below to remediate violation for : Enable Intelligence for impersonation protection, Please follow steps below to remediate violation for : Quarantine policy for anti-malware policy, Please follow steps below to remediate violation for : Checks a list of known, malicious links when users click links in email. URLs are rewritten by default., Please follow steps below to remediate violation for : Apply Safe Links to email messages sent within the organization Microsoft Teams Tenant - Please follow steps below to remediate violation for : Surface hub accounts can send emails Okta: Okta Instance - Please follow steps below to remediate violation for : Improved email magic link authentication experience Salesforce: Salesforce Organization - Please follow steps below to remediate violation for : Enable email compliance with Sender Policy Framework, Please follow steps below to remediate violation for : Enable Sender ID compliance ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Restrict HR Case Updates from Personal Emails, Please follow steps below to remediate violation for : Apply Domain Separation on Dot Walked Fields Splunk: Splunk Instance - Please follow steps below to remediate violation for : Email Security For Mail Server, Please follow steps below to remediate violation for : Allowed Domains For Mail Server Workday: Workday Tenant - Please follow steps below to remediate violation for : Enable Adobe Sign Completion Email Notifications for Non-Production Tenants Youtrack: Youtrack Instance - Please follow steps below to remediate violation for : Email Verification
