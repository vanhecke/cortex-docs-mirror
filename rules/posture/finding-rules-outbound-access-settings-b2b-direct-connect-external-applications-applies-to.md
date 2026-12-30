# Outbound access settings - B2B Direct Connect - External Applications - Applies to

ID: posture/finding-rules-outbound-access-settings-b2b-direct-connect-external-applications-applies-to
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

settings apply to all external Microsoft Entra tenants except those with organization-specific settings. Below, specify whether your users and groups can be invited for B2B collaboration and the external applications they can access. Recommended Value: Should be equal to [ AllApplications ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->External Identities ->Cross-tenant access settings from left panel. Navigate to Default settings. Click on "Edit outbound defaults" under Outbound access settings. Navigate to B2B direct connect -> External applications. Select "All external applications" under Applies to. Click on "Save".
