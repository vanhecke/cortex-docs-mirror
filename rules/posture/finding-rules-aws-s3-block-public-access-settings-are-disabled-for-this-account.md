# AWS S3 Block Public Access Settings Are Disabled For This Account

ID: posture/finding-rules-aws-s3-block-public-access-settings-are-disabled-for-this-account
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies AWS accounts that have S3 Block Public Access (BPA) disabled at the account level. Disabling these settings puts all buckets in that account at risk of public exposure, data exfiltration, and destruction.
