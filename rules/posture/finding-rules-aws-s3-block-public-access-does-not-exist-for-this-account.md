# AWS S3 Block Public Access Does Not Exist For This Account

ID: posture/finding-rules-aws-s3-block-public-access-does-not-exist-for-this-account
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies AWS accounts that do not have S3 Block Public Access (BPA) existing at the account level. When these settings are missing, all buckets in that account are at risk of public exposure, data exfiltration, and destruction.
