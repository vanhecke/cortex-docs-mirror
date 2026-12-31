# Apps are configured to block redirects to unknown URLs to prevent phishing attacks
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT; SALESFORCE_ORGANIZATION; SERVICENOW_INSTANCE
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/apps-are-configured-to-block-redirects-to-unknown-urls-to-prevent-phishing-attacks

## Description

Oftentimes SaaS apps redirect users to other URLs, for example uplon login or logout. However, it is easy for attackers to modify URLs to instead take users to a malicious site. To prevent these types of attacks, make sure your apps are configured to validate all external URLs and/or block access to unknown URLs.

## Remediation

Microsoft 365: Microsoft Teams Tenant - Please follow steps below to remediate violation for : AllowCallRedirect Salesforce: Salesforce Organization - Please follow steps below to remediate violation for : Block Redirect to Unknown URL, Please follow steps below to remediate violation for : Use local storage for logout URL ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : URL Whitelist For Logout Redirects, Please follow steps below to remediate violation for : Enforce Secure Referrer Policy
