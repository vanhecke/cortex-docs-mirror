# Mandatory Mobile Browser
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001935
FType: Mandatory Mobile Browser is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mandatory-mobile-browser

## Description

If enabled, all SSO sign in attempts and outbound links will go through the specified browser for members using unmanaged devices. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on 'Security settings'. Navigate to the 'Device setting' section. Navigate to the 'Mandatory Mobile Browser' section. Click on the 'Enable' button. Select the suggested value from the dropdown of 'Mandatory Mobile Browser'. Click on the 'Enable' button.
