# Encryption at Rest using your Key Management

ID: posture/finding-rules-encryption-at-rest-using-your-key-management
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Atlas encrypts all cluster storage and snapshot volumes at rest by default and adds another layer of security by using the user's cloud provider's KMS and the MongoDB encrypted storage engine. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Navigate to 'Projects'. Click on any 'Project Name'. Navigate to 'Database & Network Access' under the 'Security' section from the left side panel. Navigate to 'Advanced' from the new left side panel of 'Database & Network Access'. Toggle the 'Encryption at Rest using your Key Management' to the suggested value. Click on 'Save'.
