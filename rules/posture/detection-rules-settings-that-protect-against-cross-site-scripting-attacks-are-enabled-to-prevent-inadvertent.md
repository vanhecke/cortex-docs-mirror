# Settings that protect against cross-site scripting attacks are enabled to prevent inadvertent injection of client-side scripts
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT; SALESFORCE_ORGANIZATION; SERVICENOW_INSTANCE; SPLUNK_INSTANCE
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/settings-that-protect-against-cross-site-scripting-attacks-are-enabled-to-prevent-inadvertent

## Description

Make sure that you have enabled settings that protect against cross-site scripting (also known as XSS). An XSS attack is a web security vulnerability that enables an attacker to compromise the interactions that users have with a vulnerable application. While these settings may block some app functionality, they are required for the best possible security posture.

## Remediation

Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Require HttpOnly attribute for Salesforce, Please follow steps below to remediate violation for : Enable URL allow list for cross-origin iframe communication for ServiceNow, Please follow steps below to remediate violation for : Enable client generated scripts sandbox for ServiceNow, Please follow steps below to remediate violation for : Disable JavaScript on Adobe 2015, Please follow steps below to remediate violation for : Disable 'Allow running plugins that are outdated', Please follow steps below to remediate violation for : Disable JavaScript on Adobe Acrobat 2017 Salesforce: Salesforce Organization - Please follow steps below to remediate violation for : Require HttpOnly attribute, Please follow steps below to remediate violation for : Enable Content Security Policy, Please follow steps below to remediate violation for : Enable Content Sniffing protection, Please follow steps below to remediate violation for : Enable CSP on Email ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Escape XML, Please follow steps below to remediate violation for : Escape HTML, Please follow steps below to remediate violation for : Allow Javascript tags in Embedded HTML, Please follow steps below to remediate violation for : Escape JavaScript, Please follow steps below to remediate violation for : HTML Sanitizer, Please follow steps below to remediate violation for : Jelly/JS Interpolation, Please follow steps below to remediate violation for : Cookies HTTP Only, Please follow steps below to remediate violation for : Escape Jelly, Please follow steps below to remediate violation for : Allow Embedded HTML Code, Please follow steps below to remediate violation for : Restrict Access to GlideSystemUserSession Scriptable API Splunk: Splunk Instance - Please follow steps below to remediate violation for : Jquery Libraries Older Than 3.5
