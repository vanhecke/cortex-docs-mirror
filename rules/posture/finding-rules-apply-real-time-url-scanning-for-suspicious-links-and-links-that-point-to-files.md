# Apply real-time URL scanning for suspicious links and links that point to files

ID: posture/finding-rules-apply-real-time-url-scanning-for-suspicious-links-and-links-that-point-to-files
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting turns on real-time scanning of links, including links in email messages that point to downloadable content. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Safe Links' option. Click on the policy name from the list of policies. On the policy panel, scroll till the end of the 'Protection settings' section and click on 'Edit protection settings'. On the 'URL & click protection settings' panel, under the 'Email' section, under the 'On: Safe Links checks a list of known, malicious links when users click links in email. URLs are rewritten by default.' section, select suggested value for 'Apply real-time URL scanning for suspicious links and links that point to files'. Click on 'Save'.
