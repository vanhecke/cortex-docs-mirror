# Block customers to bypass IP restrictions for Zendesk

ID: posture/finding-rules-block-customers-to-bypass-ip-restrictions-for-zendesk
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Disallow customers from bypassing IP restrictions in Zendesk to enforce network security policies. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To Block customers to bypass IP restrictions In Admin Center, click Account in the sidebar, then select Security > Advanced. In IP Restrictions tab, verify Allowed IP Ranges is Enabled. Verify Allow customers to bypass IP restrictions is not checked. Click Save.
