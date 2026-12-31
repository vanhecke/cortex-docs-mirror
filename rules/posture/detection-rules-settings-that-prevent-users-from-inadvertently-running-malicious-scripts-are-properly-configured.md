# Settings that prevent users from inadvertently running malicious scripts are properly configured
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT; MICROSOFT_SHAREPOINT_TENANT; POWER_BI_TENANT; SALESFORCE_ORGANIZATION; SERVICENOW_INSTANCE
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/settings-that-prevent-users-from-inadvertently-running-malicious-scripts-are-properly-configured

## Description

In a Cross-Site Request Forgery (CSRF) attack, end users inadvertently execute unwanted actions on a web application where they are currently authenticated. To protect against this, make sure that you have enabled the CSRF protection capabilities within your apps.

## Remediation

Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Enable CSRF protection on GET requests on non-setup pages for Salesforce, Please follow steps below to remediate violation for : Enable CSRF protection on POST requests on non-setup pages for Salesforce, Please follow steps below to remediate violation for : Enable anti-CSRF token for ServiceNow Microsoft Sharepoint Tenant - Please follow steps below to remediate violation for : Custom scripts setting Power Bi: Power Bi Tenant - Please follow steps below to remediate violation for : Interact with and share R and Python visuals Salesforce: Salesforce Organization - Please follow steps below to remediate violation for : Enable CSRF protection on GET requests on non-setup pages, Please follow steps below to remediate violation for : Enable CSRF protection on POST requests on non-setup pages, Please follow steps below to remediate violation for : Locker Service Content Security Policy ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : CSRF Strict Validation, Please follow steps below to remediate violation for : Anti-CSRF Token, Please follow steps below to remediate violation for : Block Expired Anti-CSRF Tokens, Please follow steps below to remediate violation for : Verify Certificate Chain and Hostname, Please follow steps below to remediate violation for : Require Write Access to Access Service Catalog Add Item Page, Please follow steps below to remediate violation for : Log HTML Sanitization, Please follow steps below to remediate violation for : Enforce OAuth State Parameter Validation
