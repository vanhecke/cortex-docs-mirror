# Custom Domain for DKIM

ID: posture/finding-rules-custom-domain-for-dkim
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Adds CNAME records to your DNS for domain-based DKIM signing. Strengthens brand identity and email trust. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to Zendesk Admin Center. Go to Channels → Email. Scroll to 'Custom domain for DKIM'. Add CNAME records for zendesk1 and zendesk2 in your DNS. Return to this setting and click 'Verify'.
