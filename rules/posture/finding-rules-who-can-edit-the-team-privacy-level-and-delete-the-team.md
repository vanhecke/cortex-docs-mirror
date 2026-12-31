# Who can edit the team privacy level and delete the team?
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ASANA_WORKSPACE
FID: 160000648
FType: Who can edit the team privacy level and delete the team? is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/who-can-edit-the-team-privacy-level-and-delete-the-team

## Description

Controls who can edit team visibility and trash teams. Recommended Value: Should be equal to [ Only team admins ]

## Remediation

Remediation Instructions: Login to 'Asana' application. Click on dropdown near 'profile' icon. Click on 'Admin console'. From Left menu navigate to 'Team'. Click on 'Created Team'. On Team Setting Page Navigate to 'Advanced'. Select recommended option for setting 'Who can edit the team privacy level and delete the team?'.
