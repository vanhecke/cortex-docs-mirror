# Authenticate Emails with SPF, DKIM, and DMARC
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002263
FType: Authenticate Emails with SPF, DKIM, and DMARC is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/authenticate-emails-with-spf-dkim-and-dmarc

## Description

Rejects or suspends emails failing SPF, DKIM, or DMARC alignment checks. Prevents spoofed or suspicious messages from reaching your system. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to Zendesk Admin Center. Navigate to Channels → Email. Scroll to 'Authenticate emails with SPF, DKIM, and DMARC'. Select 'Enhanced' mode to enforce alignment. Click Save and review suspended tickets regularly.
