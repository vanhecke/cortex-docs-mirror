# Teams accounts not managed by an org

ID: posture/finding-rules-teams-accounts-not-managed-by-an-org
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable chat and meetings with Teams users who use Microsoft accounts (MSA) or are not in an org directory . If On, users can find and chat with external Teams personal accounts (with limitations). Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Users' from left panel. Click on 'External access'. Navigate to the 'Teams accounts not managed by an organization' section. Toggle the 'People in my organization can communicate with Teams users whose accounts aren't managed by an organization.' to suggested value. Click on the 'Save' button.
