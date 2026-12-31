# Access for privileged accounts is reviewed periodically and modified as necessary to secure those accounts
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: ASANA_WORKSPACE; MICROSOFT_365_TENANT; MIRO_ORGANIZATION; OKTA_INSTANCE; SERVICENOW_INSTANCE; WORKDAY_TENANT; WRIKE_ACCOUNT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/access-for-privileged-accounts-is-reviewed-periodically-and-modified-as-necessary-to-secure

## Description

Privileged accounts have access to parts of the system that regular accounts do not, so access to these accounts must be safeguarded. Common types of privileged accounts are system default administrator accounts or service accounts that enable automated access to the system. Because compromise to a privileged account can lead to misuse of the system or takeover by a malicious actor, you must review privileged account access on a quarterly basis and adjust the access to those accounts as needed to maintain security.

## Remediation

Asana: Asana Workspace - Please follow steps below to remediate violation for : Team privacy, Please follow steps below to remediate violation for : Who can approve requests to join this team?, Please follow steps below to remediate violation for : New members invited to this team must be approved by a team admin, Please follow steps below to remediate violation for : New guests invited to this team must be approved by a team admin, Please follow steps below to remediate violation for : Only team admins can remove members or guests from this team, Please follow steps below to remediate violation for : SAML authentication, Please follow steps below to remediate violation for : Session duration for standard authentication, Please follow steps below to remediate violation for : Password strength, Please follow steps below to remediate violation for : Who can invite guests to your organization Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Remove access rights on suspicious accounts with the Admin SDHolder permission, Please follow steps below to remediate violation for : Remove local admins on identity assets, Please follow steps below to remediate violation for : Block account assumption for Zendesk Miro: Miro Organization - Please follow steps below to remediate violation for : Organization level: Restrict Brand center management to admins Okta: Okta Instance - Please follow steps below to remediate violation for : Govern Okta Admin Roles ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Enforce Strict Elevate Privilege Workday: Workday Tenant - Please follow steps below to remediate violation for : Enable Compensation Setup Segment Security Wrike: Wrike Account - Please follow steps below to remediate violation for : One-time password, Please follow steps below to remediate violation for : Access admin privileges for regular user, Please follow steps below to remediate violation for : Access admin privileges for external user
