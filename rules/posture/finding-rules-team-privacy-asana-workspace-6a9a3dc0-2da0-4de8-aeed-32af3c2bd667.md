# Team privacy
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ASANA_WORKSPACE
FID: 160000650
FType: Team privacy is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/team-privacy-asana-workspace-6a9a3dc0-2da0-4de8-aeed-32af3c2bd667

## Description

Controls who can accept or deny guest invites for a given team Values can be: all_team_members, only_team_admins. Recommended Value: Should be equal to [ Membership by request ]

## Remediation

Remediation Instructions: Login to 'Asana' application. Click on dropdown near 'profile' icon. Click on 'Admin console'. From Left menu navigate to 'Team'. Click on 'Created Team'. On Team Setting Page Navigate to 'General'. Select recommended option for setting 'Team privacy'.
