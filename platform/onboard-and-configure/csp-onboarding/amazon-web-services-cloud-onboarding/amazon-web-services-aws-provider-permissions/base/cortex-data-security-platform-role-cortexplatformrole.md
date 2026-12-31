# Cortex Data Security Platform Role (CortexPlatformRole)
> Review the Amazon Web Services (AWS) permissions that Cortex Data Security requests for the Cortex Data Security Platform Role (CortexPlatformRole) in the Base capability.
Applies to: DSPM
src: data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base/cortex-data-security-platform-role-cortexplatformrole

The primary customer-side IAM Role that Cortex Data Security assumes to perform read-only asset discovery and CSPM scanning. The role itself carries no inline statements at the Base level; it is backed entirely by AWS-managed read-only policies. Capability policies (Discovery, ADS, DSPM, Kubernetes, Automation) attach additional permissions to this same role.

Created when: Mandatory for onboarding scopes.
Trust: `sts:AssumeRole` from Cortex Data Security principal, gated by an `sts:ExternalId` condition.When DSPM is enabled, both the deployment-account `CortexPlatformRole` and every per-member-account copy (Account Group / Organization scope) additionally trust export.rds.amazonaws.com. This is required because RDS performs snapshot export to S3 under its own service principal, so it must be allowed to assume the role to write DSPM scan data into the Cortex Data Security S3 bucket.
Inline statements: None at Base level.
AWS-managed policies: `ReadOnlyAccess`, `SecurityAudit`, `AmazonMemoryDBReadOnlyAccess`, `AmazonSQSReadOnlyAccess`, `AWSOrganizationsReadOnlyAccess`
Cortex Data Security-managed policies: Required: `Cortex-DISCOVERY-Policy`Conditional by capability: `Cortex-ADS-Policy`, `Cortex-DSPM-Policy`, `Cortex-K8s-Security-Policy`, `Cortex-Automation-Policy`
Assignment scope: Deployment account; at Account Group / Organization scope. Also every member account under the target organizational unit.

**`CortexPlatformRole` permissions:**

| Permission | Purpose |
|---|---|
| arn:aws:iam::aws:policy/AmazonMemoryDBReadOnlyAccess | Grant read-only access to Amazon MemoryDB resources in the account via an AWS-managed policy. Cortex Data Security uses this to discover and assess in-memory database configurations for data security posture management. This policy provides visibility into MemoryDB clusters and their settings without modifying any customer resources. (AWS-managed policy) |
| arn:aws:iam::aws:policy/AmazonSQSReadOnlyAccess | Grant read-only access to Amazon Simple Queue Service (SQS), allowing retrieval of SQS queue attributes, messages, and configurations. Cortex Data Security uses this AWS-managed policy to inventory message queues and assess their security configurations as part of asset discovery. This policy provides visibility into SQS resources without making any modifications. (AWS-managed policy) |
| arn:aws:iam::aws:policy/AWSOrganizationsReadOnlyAccess | Grant read-only access to AWS Organizations, allowing the ability to list and view organizational configurations, metadata, and structure. Cortex Data Security uses this AWS-managed policy to understand the multi-account organizational hierarchy and assess security posture across the organization. This policy provides visibility into organizational units and policies without making any modifications. (AWS-managed policy) |
| arn:aws:iam::aws:policy/ReadOnlyAccess | Grant comprehensive read-only access to AWS services and resources, allowing Cortex Data Security to list and view configurations, metadata, and logs across the account. Cortex Data Security uses this policy to inventory and assess the security posture of all AWS resources without making any modifications. This read-only access ensures complete visibility for security monitoring while maintaining a zero-impact footprint on customer workloads. (AWS-managed policy) |
| arn:aws:iam::aws:policy/SecurityAudit | Grant access to read security configuration metadata, allowing inspection of IAM configurations, security policies, CloudTrail logs, and other security-relevant settings. Cortex Data Security uses this AWS-managed policy to assess security configurations across AWS services for compliance and posture management. This policy provides security-focused read access without the ability to modify any configurations. (AWS-managed policy) |
