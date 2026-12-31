# Cookies are secured using the HttpOnly flag to help prevent a malicious client-side script from accessing the cookie
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT; SALESFORCE_ORGANIZATION; SERVICENOW_INSTANCE
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/cookies-are-secured-using-the-httponly-flag-to-help-prevent-a-malicious-client-side-script-from

## Description

When the HTTP only flag is set on a cookie, the cookie cannot be used in a script; it can only be used in HTTP requests and responses. This prevents attackers from stealing the cookie and using it in a cross-site scripting (XSS) attack.

## Remediation

Microsoft 365: Microsoft Teams Tenant - Please follow steps below to remediate violation for : Anonymous users and dial-in callers can start a meeting Salesforce: Salesforce Organization - Please follow steps below to remediate violation for : Apply CSP directives for less common browsers ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Disable Legacy JQuery Behavior, Please follow steps below to remediate violation for : Disable Secure Cookie Debugging
