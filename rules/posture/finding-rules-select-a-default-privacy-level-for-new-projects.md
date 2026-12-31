# Select a default privacy level for new projects
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ASANA_WORKSPACE
FID: 160000663
FType: Select a default privacy level for new projects is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/select-a-default-privacy-level-for-new-projects

## Description

Access to a project in Asana is contextual and there are a variety of situations which determine access. If someone has access to a project, they have access to all tasks and messages within it. Recommended Value: Should be equal to [ Private to members ]

## Remediation

Remediation Instructions: Login to 'Asana' application. Click on dropdown near 'profile' icon. Click on 'Admin console'. From Left menu navigate to 'Security'. Click on 'Project settings'. Check for Project privacy and access settings.
