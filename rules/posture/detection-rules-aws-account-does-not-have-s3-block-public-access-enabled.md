# AWS Account does not have S3 Block Public Access enabled

ID: posture/detection-rules-aws-account-does-not-have-s3-block-public-access-enabled
Severity: Low
Type: Detection
MITRE: T1530 (T1530) (T1530)
Tactics: TA0009 (TA0009) (TA0009)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies AWS accounts that do not have S3 Block Public Access (BPA) enabled at the account level. Disabling or deleting these settings puts all buckets in that account at risk of public exposure, data exfiltration, and destruction.

## Response

Manual steps: AWS Account - Enable Block Public Access for the account: Navigate to the Amazon S3 console. Select Account and organization settings. Under Block Public Access settings for this account, ensure that all settings are enabled to block all public access. CLI code: AWS Account - Enable Block Public Access for the account: Navigate to AWS homepage. Open Cloudshell. Run the following command: <code>aws s3control put-public-access-block --account-id {entity} \</code> <code>--public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,\</code> BlockPublicPolicy=true,RestrictPublicBuckets=true"</code>
