# Identity with adminCount attribute set

ID: posture/finding-rules-identity-with-admincount-attribute-set
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies accounts that have the adminCount attribute set to 1. The adminCount attribute is automatically set by the Security Descriptor Propagator (SDProp) process when an account is added to a privileged group. This attribute is not automatically cleared when the account is removed from the privileged group.
