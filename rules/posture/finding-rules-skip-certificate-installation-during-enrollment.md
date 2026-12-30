# Skip certificate installation during enrollment

ID: posture/finding-rules-skip-certificate-installation-during-enrollment
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Certificate installation step is skipped during enrollment if your environment has an SSL certificate that was obtained from an internal CA or a trusted third-party vendor. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "User-Initiated enrollment" tab. Under 'General' tab go to "Skip certificate installation during enrollment". Choose the recommended value for this setting. [Enable]
