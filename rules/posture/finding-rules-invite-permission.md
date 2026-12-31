# Invite Permission
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CONVO_ORGANIZATION
FID: 160002603
FType: Invite Permission is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/invite-permission

## Description

Allow specific members to send invites to network and groups. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile' at the top right corner. Click on the 'Settings' option. Click on 'Manage users' from the left panel. Click on the 'General' tab. Navigate to 'Invite Permission' section. Select suggested values for the 'Allow only specific members to send invites to network and groups' checkbox. Manage users under 'Allowed members'.
