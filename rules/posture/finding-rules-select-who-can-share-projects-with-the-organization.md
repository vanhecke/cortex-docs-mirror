# Select who can share projects with the organization
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ASANA_WORKSPACE
FID: 160000662
FType: Select who can share projects with the organization is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/select-who-can-share-projects-with-the-organization

## Description

This setting controls which users are allowed to share projects outside their team, making the projects visible and accessible to the whole organization. It helps manage collaboration and ensures that only authorized users can share projects broadly. Recommended Value: Should be equal to [ No one ]

## Remediation

Remediation Instructions: Login to 'Asana' application. Click on dropdown near 'profile' icon. Click on 'Admin console'. From Left menu navigate to 'Security'. Click on 'Project settings'. Check for Project privacy and access settings.
