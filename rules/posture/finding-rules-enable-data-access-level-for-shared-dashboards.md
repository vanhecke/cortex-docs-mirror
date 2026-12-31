# Enable Data Access Level for Shared Dashboards
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002089
FType: Data Access Level for Shared Dashboards is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-data-access-level-for-shared-dashboards

## Description

Set the default data access level for all newly created dashboards to the viewer's role access filter. Otherwise, freshly made dashboards will default to the sharer's role access filter and might display data that the viewer's role doesn't allow them to view. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Policies' tab. Set the suggested value for 'Enable Data Access Level for Shared Dashboards' checkbox under the 'Data Access Level for Shared Dashboards' section.
