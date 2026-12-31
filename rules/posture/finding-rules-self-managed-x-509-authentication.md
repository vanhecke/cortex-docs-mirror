# Self-managed X.509 Authentication
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MONGODB_ATLAS_ORGANIZATION
FID: 160001298
FType: Self-managed X.509 Authentication is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/self-managed-x-509-authentication

## Description

The setting provides database users access to the database deployments in the project. Database users are separate from Atlas users. Database users have access to MongoDB databases, while Atlas users have access to the Atlas application. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Navigate to 'Projects'. Click on any 'Project Name'. Navigate to 'Database & Network Access' under the 'Security' section from the left side panel. Navigate to 'Advanced' from the new left side panel of 'Database & Network Access'. Toggle the 'Self-managed X.509 Authentication' to the suggested value. Click on 'Save'.
