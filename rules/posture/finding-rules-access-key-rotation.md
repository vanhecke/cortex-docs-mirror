# Access key rotation
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002105
FType: Access key rotation is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/access-key-rotation

## Description

Regularly rotating keys is a security best practice for the following reasons: - Limit the number of encrypted messages available to cryptanalysis for a specific key. - Makes it easy to comply with standardized security practices such as PCI DSS (Payment Card Industry Data Security Standard). To ensure your system is prepared in the event you need to rotate to a stronger algorithm or a key leak. Recommended Value: Should not be equal to [ Never ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' from the top panel. Navigate to on 'Account Security Settings'. Click on 'Policies' tab. Select the suggested value from 'Access Keys Expiration' dropdown list.
