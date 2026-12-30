# Phishing email threshold

ID: posture/finding-rules-phishing-email-threshold
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This threshold controls the sensitivity for applying machine learning models to messages for determining a phishing verdict. Recommended Value: Should be equal to [ 4 ]

## Response

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Anti-phishing' option. Click on the policy name from the list of policies. On the policy panel, scroll till the end of the 'Phishing threshold & protection' section and click on 'Edit protection settings'. On the 'Edit protection settings' panel, select suggested value for 'Phishing email threshold'. Click on 'Save'.
