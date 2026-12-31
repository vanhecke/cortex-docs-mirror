# Admins are required to log in again when invoking the login as user function to prevent impersonation attacks
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION; DOCUSIGN_ORGANIZATION; MICROSOFT_365_TENANT; MONGODB_ATLAS_ORGANIZATION; PAGERDUTY_INSTANCE; SALESFORCE_ORGANIZATION; SERVICENOW_INSTANCE; YOUTRACK_INSTANCE; ZENDESK_INSTANCE; ZOOM_ACCOUNT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/admins-are-required-to-log-in-again-when-invoking-the-login-as-user-function-to-prevent

## Description

While allowing administrators to log in as users to act on the user's behalf, for example for troubleshooting purposes, this functionality must be configured to require admins to log in when accessing the system as another user in order to prevent the risk of impersonation attacks or escalation of privileges.

## Remediation

Box: Box Organization - Please follow steps below to remediate violation for : Self signup DocuSign: Docusign Organization - Please follow steps below to remediate violation for : Login Requirements Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Disable Administrators Can Log In As Any User for Salesforce, Please follow steps below to remediate violation for : Force (admin) relogin after Login-As-User for Salesforce, Please follow steps below to remediate violation for : Enable 'Apply UAC restrictions to local accounts on network logons', Please follow steps below to remediate violation for : Enable 'Require domain users to elevate when setting a network's location' MongoDB Atlas: MongoDB Atlas Organization - Please follow steps below to remediate violation for : Self-managed X.509 Authentication PagerDuty: Pagerduty Instance - Please follow steps below to remediate violation for : Single Sign-On (SSO) Salesforce: Salesforce Organization - Please follow steps below to remediate violation for : Force relogin after Login-As-User, Please follow steps below to remediate violation for : Administrators Can Log in as Any User, Please follow steps below to remediate violation for : Enable user switching ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Log User Impersonation Youtrack: Youtrack Instance - Please follow steps below to remediate violation for : Throttling by login Zendesk: Zendesk Instance - Please follow steps below to remediate violation for : Account Assumption Zoom: Zoom Account - Please follow steps below to remediate violation for : Require admin approval for adding external users in group chats and channels
