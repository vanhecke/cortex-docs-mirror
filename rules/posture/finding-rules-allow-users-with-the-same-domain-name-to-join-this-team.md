# Allow users with the same domain name to join this team
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002957
FType: Allow users with the same domain name to join this team is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-with-the-same-domain-name-to-join-this-team

## Description

This setting will allow the user in the domain to find and join the team without any invite from the team admin. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Roles and Permissions' option. Navigate to the 'Allow users with the same domain name to join this team' section. Toggle the 'Allow users with the same domain name to join this team' to the suggested value.
