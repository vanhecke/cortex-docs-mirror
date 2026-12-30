# Atlassian mobile app security - App access requirement

ID: posture/finding-rules-atlassian-mobile-app-security-app-access-requirement
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Define and enforce security requirements for accessing Atlassian mobile apps to ensure secure usage. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To set this policy: Go to Security and Mobile app policy in the Atlassian admin dashboard. Click on "Create mobile app policy" or "edit" (in case a policy already exists). Mark all the three options: Block compromised devices. Require data encryption. Require biometric authentication or a device passcode. Note that all the three options must be checked in order to comply. Note that the 'minimum OS version' is not mandatory for this control, but the recommendation is to set it to the latest.
