# OCI User with Risky Capabilities found
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: CIEM
Assets: OCI_IAM_USER
Clouds: OCI
FID: 40005539
FType: OCI user with risky capabilities found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/oci-user-with-risky-capabilities-found

## Description

Identifies OCI IAM Users that have risky capabilities enabled, including API signing keys, auth tokens, customer secret keys, database credentials, OAuth2 client credentials, and SMTP credentials. These credential types broaden the identity's credential footprint and increase the attack surface and the risk of credential compromise.
