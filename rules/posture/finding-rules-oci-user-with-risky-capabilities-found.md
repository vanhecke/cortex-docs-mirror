# OCI User with Risky Capabilities found

ID: posture/finding-rules-oci-user-with-risky-capabilities-found
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies OCI IAM Users that have risky capabilities enabled, including API signing keys, auth tokens, customer secret keys, database credentials, OAuth2 client credentials, and SMTP credentials. These credential types broaden the identity's credential footprint and increase the attack surface and the risk of credential compromise.
