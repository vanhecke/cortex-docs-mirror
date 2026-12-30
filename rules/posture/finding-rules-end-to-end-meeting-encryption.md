# End-to-end meeting encryption

ID: posture/finding-rules-end-to-end-meeting-encryption
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting determines whether end-to-end encrypted meetings are available for users. This setting requires a Teams Premium license. Read more about how to require end-to-end encryption for sensitive Teams meetings. Recommended Value: Should be equal to [ DisabledUserOverride ]

## Response

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Click on 'Enhanced encryption policies'. Click on 'Global (Org-wide default)' policy name. Select suggested value for 'End-to-end meeting encryption' dropdown. Click on 'Save' button.
