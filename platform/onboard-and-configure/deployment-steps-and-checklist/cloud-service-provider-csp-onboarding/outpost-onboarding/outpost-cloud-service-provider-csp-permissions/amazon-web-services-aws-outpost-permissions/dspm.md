# Data Security Posture Management (DSPM) permissions
> Review the AWS permissions that Cortex uses for DSPM scans in an outpost, organized by policy.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm

DSPM permissions let the outpost scan your data stores for sensitive data. Cortex creates temporary copies of the data in the outpost account, scans them there, and deletes them after the scan.

The following table lists the policies that DSPM uses:

| Role or policy | Description | Created |
|---|---|---|
| [Outbound identity federation policy (allow\_outbound\_federation\_policy)](../../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/allow-outbound-federation-policy.md) | Lets the DSPM scanner request short-lived identity tokens, so that no long-lived credentials are needed. Tokens are valid for up to one hour. | For every outpost |
| [Redshift scanning policy (redshit-operations)](dspm/redshit-operations.md) | Lets Cortex create, query, and delete the temporary Redshift Serverless resources for scans in the outpost account. | For every outpost |
| [Redshift scanning policy, CloudFormation only (redshit-operations)](../../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/redshit-operations-cloudformation-only.md) | Lets Cortex run and track SQL statements for Amazon Redshift scans, in outposts that you deployed with an earlier CloudFormation template. | For outposts that you deployed with an earlier CloudFormation template. The current template doesn't include these permissions. |
| [Main outpost role EC2 policy (saas-role-policy-ec2)](dspm/saas-role-policy-ec2.md) | Lets Cortex create, attach, and delete the temporary volumes for scans in the outpost account. | For every outpost |
