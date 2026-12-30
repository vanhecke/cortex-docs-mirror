# Wait for URL scanning to complete before delivering the message

ID: posture/finding-rules-wait-for-url-scanning-to-complete-before-delivering-the-message
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting specifies whether to deliver email messages only after Safe Links scanning is complete. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Safe Links' option. Click on the policy name from the list of policies. On the policy panel, scroll till the end of the 'Protection settings' section and click on 'Edit protection settings'. On the 'URL & click protection settings' panel, under the 'Email' section, under the 'On: Safe Links checks a list of known, malicious links when users click links in email. URLs are rewritten by default.' section, under the 'Apply real-time URL scanning for suspicious links and links that point to files' section, select suggested value for 'Wait for URL scanning to complete before delivering the message'. Click on 'Save'.
