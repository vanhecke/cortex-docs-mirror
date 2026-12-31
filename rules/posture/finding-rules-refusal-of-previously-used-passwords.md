# Refusal of Previously Used Passwords
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_ONE_ORGANIZATION
FID: 160002945
FType: Refusal of Previously Used Passwords is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/refusal-of-previously-used-passwords

## Description

This setting will enforces users not to set recently used passwords as new ones. Recommended Value: At least [ 8 ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of the 'Configure Settings' in the upper right corner. Click on 'Security' from the extended left panel. Click on 'Getting started' under the 'Security Policies' tab. Click on 'Default Policy' & the side dashboard will open. Click on the 'Password Policy' tab. Click on the 'Setup' button. Navigate to the 'Refusal of Previously Used Passwords' section. Select the suggested value for the 'Refusal of Previously Used Passwords' dropdown. Click on the 'Update Policy' button.
