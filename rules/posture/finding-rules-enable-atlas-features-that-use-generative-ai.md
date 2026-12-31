# Enable Atlas features that use generative AI
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MONGODB_ATLAS_ORGANIZATION
FID: 160001308
FType: Atlas features that use generative AI is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-atlas-features-that-use-generative-ai

## Description

This will allow Atlas features using generative AI to be enabled in all projects. When this setting is turned on, Project Owners may be able to enable or disable individual AI features at the project level. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Click on the 'Organization Settings' option from the bottom of the left side panel. Toggle the 'Enable Atlas features that use generative AI' to the suggested value.
