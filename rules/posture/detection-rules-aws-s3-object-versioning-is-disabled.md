# AWS S3 Object Versioning is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000178
FType: AWS S3 Object Versioning is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-object-versioning-is-disabled

## Description

AWS S3 buckets lacking Object Versioning are susceptible to data loss and unauthorized modification. Data modification or deletion cannot be easily reversed without this crucial feature. Amazon S3 Object Versioning creates a versioned copy of every object uploaded to a bucket. Disabling this setting exposes data to accidental deletion or malicious overwriting. Attackers could exploit this misconfiguration to tamper with or permanently remove sensitive information, leading to data breaches and significant compliance issues. The impact of this misconfiguration includes irreversible data loss, potential regulatory violations, and reputational damage. Enabling Object Versioning provides a safety net against accidental or malicious data changes, ensuring data recoverability and maintaining business continuity. Implement Object Versioning on all S3 buckets. Regularly audit bucket configurations to ensure the setting remains enabled. Consider implementing lifecycle policies for versioned objects to manage storage costs effectively while retaining necessary data versions.

## Remediation

Log into your AWS Console and select the S3 service. Choose the reported S3 bucket and click the Properties tab in the upper right frame. Expand the Versioning option Click Enable Versioning Click Save
