# Who can approve requests to join this team?
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ASANA_WORKSPACE
FID: 160000651
FType: Who can approve requests to join this team? is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/who-can-approve-requests-to-join-this-team

## Description

Controls who can accept or deny member invites for a given team. Recommended Value: Should be equal to [ Only team admins ]

## Remediation

Remediation Instructions: Login to 'Asana' application. Click on dropdown near 'profile' icon. Click on 'Admin console'. From Left menu navigate to 'Team'. Click on 'Created Team'. On Team Setting Page Navigate to 'Advanced'. Select recommended option for setting 'Who can approve requests to join this team?'.
