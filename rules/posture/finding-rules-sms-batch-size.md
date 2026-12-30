# SMS batch size

ID: posture/finding-rules-sms-batch-size
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The number of passcodes to be sent in each text message. The additional passcodes can be stored for later authentications (when traveling, etc.). You may specify up to 10 passcodes. The Universal Prompt will always send one passcode at a time. Recommended Value: Should be equal to [ 1 ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal. Click on Settings. Click on SMS Passcodes. Go to SMS Batch Size. Set a minimum of 1 passcode.
