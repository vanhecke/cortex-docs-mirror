# Push-Based Log Export

ID: posture/finding-rules-push-based-log-export
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allows you to configure Atlas to automatically export database logs to an AWS S3 bucket. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. From 'Organization Overview', navigate to 'Projects'. Click on any 'Project Name'. Navigate to 'Database & Network Access' under the 'Security' section from the left side panel. Navigate to 'Advanced' from the new left side panel of 'Database & Network Access'. Toggle the 'Push-Based Log Export' to the suggested value. Click on 'Save'.
