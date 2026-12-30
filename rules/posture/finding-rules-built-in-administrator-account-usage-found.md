# Built-in Administrator account usage found

ID: posture/finding-rules-built-in-administrator-account-usage-found
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies if the built-in Administrator account (SID-500) has been used recently. The built-in Administrator account should be reserved for emergency use only. Regular use of this account increases the risk of credential exposure, as its password is often shared with the Directory Services Restore Mode (DSRM) password.
