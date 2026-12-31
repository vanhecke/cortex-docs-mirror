# Teams accounts not managed by an org
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001449
FType: Teams accounts not managed by an org is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/teams-accounts-not-managed-by-an-org

## Description

Enable chat and meetings with Teams users who use Microsoft accounts (MSA) or are not in an org directory . If On, users can find and chat with external Teams personal accounts (with limitations). Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Users' from left panel. Click on 'External access'. Navigate to the 'Teams accounts not managed by an organization' section. Toggle the 'People in my organization can communicate with Teams users whose accounts aren't managed by an organization.' to suggested value. Click on the 'Save' button.
