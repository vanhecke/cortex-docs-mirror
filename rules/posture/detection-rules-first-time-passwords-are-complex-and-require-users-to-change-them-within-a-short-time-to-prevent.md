# First time passwords are complex and require users to change them within a short time to prevent unauthorized access
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: FIGMA_ORGANIZATION; MICROSOFT_365_TENANT; MIRO_ORGANIZATION; SERVICENOW_INSTANCE; WORKDAY_TENANT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/first-time-passwords-are-complex-and-require-users-to-change-them-within-a-short-time-to-prevent

## Description

Default passwords assigned to new users are often simple to hack, allowing an attacker to gain easy access to your systems. There are several things you can do to mitigate this risk, including using complex default passwords and distributing them securely. Additionally, setting an expiration window before which the user must sign in and set their own complex password further reduces the risk.

## Remediation

Figma: Figma Organization - Please follow steps below to remediate violation for : Password protection Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Obscure secret answer for password resets for Salesforce, Please follow steps below to remediate violation for : Enable 'Limit local account use of blank passwords to console logon only' Miro: Miro Organization - Please follow steps below to remediate violation for : Organization level: Require complex board password, Please follow steps below to remediate violation for : Organization level: Require complex board password - password length, Please follow steps below to remediate violation for : Organization level: Require complex board password - Special characters, Please follow steps below to remediate violation for : Organization level: Require complex board password - Upper and lowercase letters, Please follow steps below to remediate violation for : Organization level: Require complex board password - Numbers ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Disable Creating Users from Incoming Emails Workday: Workday Tenant - Please follow steps below to remediate violation for : Email Temporary Password to New Accounts
