# Use Trusted IP Ranges
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: INFORMATICA_ADDRESS_ORGANIZATION
FID: 160002664
FType: Use Trusted IP Ranges is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/use-trusted-ip-ranges

## Description

Enables configuring safe listing IPs that would be allowed to access the application. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Login into the Application. Click on 'Administrator' on the 'My Services' page. Click on the 'Organization Settings' menu. Navigate to the 'Authentication' section. Select the suggested value for the 'Use Trusted IP Ranges' checkbox. Input the required details in the textbox against 'Allowed Trusted IP Ranges'. Click on the 'Save' button which is in the right upper corner.
