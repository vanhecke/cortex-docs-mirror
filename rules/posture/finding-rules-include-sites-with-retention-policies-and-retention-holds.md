# Include sites with retention policies and retention holds

ID: posture/finding-rules-include-sites-with-retention-policies-and-retention-holds
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sites that are under retention policies or retention holds (for compliance or legal reasons) are included in the lifecycle management policy. This means these sites will be evaluated for inactivity, and-depending on your policy-site owners may receive notifications to certify activity or consider deletion, just like any other site. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Site lifecycle management' from left menu bar. Click on 'Scope and Edit Scope. Select suggested value for 'Include sites with retention policies and retention holds' checkbox. Click on 'Save' button.
