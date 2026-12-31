# Backend integration
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: FIGMA_ORGANIZATION
FID: 160002637
FType: Backend integration is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/backend-integration

## Description

Allow members to use Supabase for site and web app backends. Recommended Value: Should be equal to [ Enable(default) ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the left sidebar. Select the 'Settings' tab. Navigate to 'External access'. Click on 'Backend integration'. Select setting as per suggested value and click on 'Save' button.
