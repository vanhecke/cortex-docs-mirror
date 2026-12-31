# Session settings are configured to prevent hijacking attacks in which an attacker impersonates a legitimate user
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: FIGMA_ORGANIZATION; SALESFORCE_ORGANIZATION; SERVICENOW_INSTANCE; SUMOLOGIC_INSTANCE; YOUTRACK_INSTANCE; ZOHO_ONE_ORGANIZATION
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/session-settings-are-configured-to-prevent-hijacking-attacks-in-which-an-attacker-impersonates-a

## Description

A session is a series of HTTP requests and responses associated with a single user. Many SaaS apps issue session cookies for users upon authentication that allow the user to access and use the system without needing to authenticate. If an attacker gets access to a session cookie, they can impersonate the user within the app. To prevent these types of attacks, you must securely configure the session settings. For example, you can lock sessions to the domain in which they originated, use POST requests for cross-domain sessions, rotate HTTP session identifiers, use secure session cookies, and configure max-age and expiration settings.

## Remediation

Figma: Figma Organization - Please follow steps below to remediate violation for : Domain capture Salesforce: Salesforce Organization - Please follow steps below to remediate violation for : Lock sessions to the domain in which they were first used, Please follow steps below to remediate violation for : Lock sessions to the IP address from which they originated, Please follow steps below to remediate violation for : Use POST requests for cross-domain sessions ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Rotate HTTP Session Identifiers, Please follow steps below to remediate violation for : Secure Session Cookies, Please follow steps below to remediate violation for : Minimize Concurrent Interactive Session Quantity Sumologic: Sumologic Instance - Please follow steps below to remediate violation for : Enable Per User Concurrent Sessions Limit Youtrack: Youtrack Instance - Please follow steps below to remediate violation for : Allow All Origins, Please follow steps below to remediate violation for : Allowed Origins Zoho One: Zoho One Organization - Please follow steps below to remediate violation for : Concurrent Sessions
