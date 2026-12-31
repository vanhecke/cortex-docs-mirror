# Human Credentials Not Rotated
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: SAAS_IDENTITY
Assets: AUTH0_USER; ENTRAID_USER; JAMF_PRO_USER; JUMPCLOUD_USER; LASTPASS_USER; MULESOFT_USER; ONELOGIN_USER; QUALTRICS_USER
FID: 200000002
FType: Credentials not rotated
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/human-credentials-not-rotated

## Description

Identifies users with credentials (passwords) that have not been rotated for more than 90 days.
