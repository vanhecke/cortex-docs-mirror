# Identity with constrained delegation enabled

ID: posture/finding-rules-identity-with-constrained-delegation-enabled
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies accounts configured for constrained delegation (msDS-AllowedToDelegateTo). Constrained delegation allows an account to impersonate users to specific services. This finding checks for the protocol transition flag (TRUSTED_TO_AUTH_FOR_DELEGATION), and identifies ghost SPNs (delegation targets whose hosts no longer exist in the environment). This finding serves as the base for detecting specific constrained delegation misconfigurations such as delegation to krbtgt, delegation to DC services, ghost SPN delegation, and protocol transition.
