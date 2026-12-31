# Enable Share Dashboards Outside of the Organization
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002088
FType: Share Dashboards Outside of the Organization is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-share-dashboards-outside-of-the-organization

## Description

Allows people outside the organization view a dashboard without logging in. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Policies' tab. Set the suggested value for 'Enable Share Dashboards Outside of the Organization' checkbox under the 'Share Dashboards Outside of the Organization' section.
