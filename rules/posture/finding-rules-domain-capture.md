# Domain capture
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: FIGMA_ORGANIZATION
FID: 160002644
FType: Domain capture is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/domain-capture

## Description

Domain capture lets you automatically add people with a company email address to your Figma organization. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: LLog into the application. Click on 'Admin' in the left sidebar. Select the 'Settings' tab. Navigate to 'Login and provisioning' Click on 'Manage domains'. Navigate to the Domain capture. Select setting as per suggested value and click on 'Save' button.
