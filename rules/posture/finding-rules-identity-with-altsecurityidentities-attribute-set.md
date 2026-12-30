# Identity with altSecurityIdentities attribute set

ID: posture/finding-rules-identity-with-altsecurityidentities-attribute-set
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies accounts with the altSecurityIdentities attribute configured. The altSecurityIdentities attribute is used to create mappings for X.509 certificates and external Kerberos accounts. When configured, it can allow impersonation or unauthorized access if values are added that map to other accounts.
