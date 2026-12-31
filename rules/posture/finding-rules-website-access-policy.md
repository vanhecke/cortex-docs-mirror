# Website Access Policy
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002847
FType: Website Access Policy is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/website-access-policy

## Description

This policy allows restricting website access to computers that are authorized to run the client and ensures the website can only be launched directly from the client via the Browse. Recommended Value: Should be equal to [ Company users can access My Syncplicity and use any Add-ins only from computers running an authenticated Syncplicity client. The mobile website will be inaccessible. This does not restrict access to administrators ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Web Apps' section under policies. Click on the 'Access Restrictions' to expand. Navigate to the 'Website Access Policy'. Select the suggested value from the options listed. Click on the 'Save' button.
