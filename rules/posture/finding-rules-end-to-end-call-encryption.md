# End-to-end call encryption

ID: posture/finding-rules-end-to-end-call-encryption
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting determines whether end-to-end encrypted calling is available for users. Read more about how to configure end-to-end encryption for one-to-one Microsoft Teams calls. Recommended Value: Should be equal to [ DisabledUserOverride ]

## Response

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Click on 'Enhanced encryption policies'. Click on 'Global (Org-wide default)' policy name. Select suggested value for 'End-to-end call encryption' dropdown. Click on 'Save' button.
