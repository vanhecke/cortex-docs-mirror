# User session settings are configured to minimize the exposure an attacker has to hijack an active session
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT; QUALTRICS_ORGANIZATION; SALESFORCE_ORGANIZATION; SERVICENOW_INSTANCE; SHOPIFY_INSTANCE; SUMOLOGIC_INSTANCE; WEBEX_ORGANIZATION; YOUTRACK_INSTANCE; ZOOM_ACCOUNT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-session-settings-are-configured-to-minimize-the-exposure-an-attacker-has-to-hijack-an

## Description

To prevent attackers from hijacking user sessions make sure you configure session settings to limit the exposure an attacker has. Settings such as "Remember Me" should be disabled, and the amount of time a user can access the system using a session cookie without authentication must be limited.

## Remediation

Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Ensure Sign-in frequency is enabled and browser sessions are not persistent for Administrative users, Please follow steps below to remediate violation for : Disable Caching and Autocomplete on Login Page via Session settings for Salesforce, Please follow steps below to remediate violation for : Lock sessions to the domain in which they were first used for Salesforce, Please follow steps below to remediate violation for : Set default cache-control HTTP header value to private for ServiceNow Qualtrics: Qualtrics Organization - Please follow steps below to remediate violation for : Maximum Concurrent User Salesforce: Salesforce Organization - Please follow steps below to remediate violation for : Remember me until logout ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Remove Remember Me, Please follow steps below to remediate violation for : Limit concurrent sessions across all nodes, Please follow steps below to remediate violation for : Limit Concurrent Interactive Sessions, Please follow steps below to remediate violation for : Enable UserCookie Version 3.1, Please follow steps below to remediate violation for : Session Window Timeout, Please follow steps below to remediate violation for : Session Activity Timeout Shopify: Shopify Instance - Please follow steps below to remediate violation for : Sign-in links, Please follow steps below to remediate violation for : Use Cookie banner automated settings Sumologic: Sumologic Instance - Please follow steps below to remediate violation for : Remember browser Webex: Webex Organization - Please follow steps below to remediate violation for : Remember Me Controls Youtrack: Youtrack Instance - Please follow steps below to remediate violation for : Remember Me duration Zoom: Zoom Account - Please follow steps below to remediate violation for : Automatically save all in-meeting chats
