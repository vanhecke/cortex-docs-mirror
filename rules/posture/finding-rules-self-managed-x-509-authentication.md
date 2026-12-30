# Self-managed X.509 Authentication

ID: posture/finding-rules-self-managed-x-509-authentication
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The setting provides database users access to the database deployments in the project. Database users are separate from Atlas users. Database users have access to MongoDB databases, while Atlas users have access to the Atlas application. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Navigate to 'Projects'. Click on any 'Project Name'. Navigate to 'Database & Network Access' under the 'Security' section from the left side panel. Navigate to 'Advanced' from the new left side panel of 'Database & Network Access'. Toggle the 'Self-managed X.509 Authentication' to the suggested value. Click on 'Save'.
