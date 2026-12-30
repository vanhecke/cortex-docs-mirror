# Identity with shadow credentials configured

ID: posture/finding-rules-identity-with-shadow-credentials-configured
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies accounts with the msDS-KeyCredentialLink attribute set. Shadow credentials can be used to authenticate as the account without knowing its password, bypassing standard authentication controls. Tools like Whisker and pyWhisker can set this attribute.
