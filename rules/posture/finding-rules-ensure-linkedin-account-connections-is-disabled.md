# Ensure 'LinkedIn account connections' is disabled

ID: posture/finding-rules-ensure-linkedin-account-connections-is-disabled
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Disable 'LinkedIn account connections' to prevent users from connecting their personal LinkedIn accounts to your organization's systems or applications, thereby reducing the risk of data leakage or unauthorized access through social engineering. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To disable LinkedIn account connections: Navigate to Microsoft Entra ID admin center https://entra.microsoft.com/ Click to expand Microsoft Entra ID > Users select User settings. Under LinkedIn account connections select No. Click Save at the top of the page.
