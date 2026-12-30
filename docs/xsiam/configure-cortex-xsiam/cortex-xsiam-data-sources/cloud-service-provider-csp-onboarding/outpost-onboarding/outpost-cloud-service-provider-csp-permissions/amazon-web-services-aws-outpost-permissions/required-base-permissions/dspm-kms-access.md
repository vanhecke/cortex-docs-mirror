# dspm-kms-access

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Outpost Cloud Service Provider (CSP) permissions > Amazon Web Services (AWS) outpost permissions > Required base permissions > dspm-kms-access
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/dspm-kms-access
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/dspm-kms-access
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/dspm-kms-access
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/dspm-kms-access
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/dspm-kms-access
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) outpost permissions that Cortex XSIAM requests for the dspm-kms-access policy in the Required base permissions module.

The following AWS permissions are granted by the `dspm-kms-access` policy.

| Permission | Scope | Used By IAM Roles | Description |
| --- | --- | --- | --- |
| `kms:*` | Keys must be accessed through a legitimate, identified AWS service (such as S3, RDS, EC2, and so on). | `dspm_scanner` | Perform cryptographic operations. This broad permission is required to handle encrypted data during the scanning process. It allows the scanner to decrypt volumes or snapshots encrypted with KMS keys to perform the analysis. |
| `kms:Decrypt` | Redshift: keys accessed via the `redshift-serverless` service; DSPM: any key the scanner is otherwise granted access to. | `dspm_scanner`, `gcp_saas_role` | Decrypt KMS-encrypted data during scanning. |
| `kms:DescribeKey` | Redshift: keys accessed via the `redshift-serverless` service; DSPM: any key the scanner is otherwise granted access to. | `dspm_scanner`, `gcp_saas_role` | Retrieve metadata about a KMS key. Used to validate key configuration before decrypting Redshift (DSPM) data or customer data accessed by the DSPM scanner. |
