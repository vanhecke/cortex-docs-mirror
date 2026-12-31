# Custom Domain for DKIM
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002264
FType: Custom Domain for DKIM is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/custom-domain-for-dkim

## Description

Adds CNAME records to your DNS for domain-based DKIM signing. Strengthens brand identity and email trust. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to Zendesk Admin Center. Go to Channels → Email. Scroll to 'Custom domain for DKIM'. Add CNAME records for zendesk1 and zendesk2 in your DNS. Return to this setting and click 'Verify'.
