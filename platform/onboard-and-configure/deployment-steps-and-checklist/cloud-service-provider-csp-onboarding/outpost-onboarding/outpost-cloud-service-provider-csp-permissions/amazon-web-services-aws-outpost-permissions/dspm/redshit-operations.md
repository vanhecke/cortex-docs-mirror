# Redshift scanning policy (redshit-operations)
> Review the AWS permissions that Cortex uses to scan Amazon Redshift data for DSPM in an outpost.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/redshit-operations, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/redshit-operations

Customer-managed policy that lets Cortex scan Amazon Redshift data. Cortex restores the data to a temporary Redshift Serverless workgroup in the outpost account, scans it there, and then deletes the workgroup.

Created: For every outpost.
Attached to: The main outpost role: `gcp_saas_role` (Terraform) or `{name-prefix}-gcp-saas-role` (CloudFormation).
Assignment scope: Outpost account only.
Used by: Cortex, to run Amazon Redshift scans.

**`redshit-operations` permissions:**

| Permission | Purpose | Scope |
|---|---|---|
| `ec2:DescribeAccountAttributes` | Describe account attributes. This provides Cortex with essential context about the AWS account environment, such as supported platforms and quotas, to ensure that resources are provisioned correctly and within limits. | All resources |
| `iam:CreateServiceLinkedRole` | Create a service-linked role. This permission is specifically needed to create the necessary roles for Amazon Redshift if they do not already exist, enabling the Redshift service to access other AWS resources on your behalf. | The service-linked role for Amazon Redshift only |
| `redshift-data:DescribeStatement` | Describe SQL execution status. This provides detailed information about the state of a running or completed query, allowing Cortex to track progress and troubleshoot data retrieval. | All resources |
| `redshift-data:DescribeTable` | Describe a table. This permission allows Cortex to retrieve the schema/metadata of a Redshift table to drive data classification and discovery. | Redshift Serverless workgroups that have the `managed_by: paloaltonetworks` tag |
| `redshift-data:ExecuteStatement` | Execute a SQL statement. This permission allows Cortex to run individual queries against a Redshift database to extract schema information or sample data for classification purposes. | Redshift Serverless workgroups that have the `managed_by: paloaltonetworks` tag |
| `redshift-data:GetStatementResult` | Get SQL statement results. This allows Cortex to retrieve the actual data returned by a query, which is necessary for analyzing the content of the database for sensitive information. | All resources |
| `redshift-data:ListDatabases` | List databases. This permission allows Cortex to enumerate the databases within a Redshift Serverless workgroup so it can target them for data classification scans. | Redshift Serverless workgroups that have the `managed_by: paloaltonetworks` tag |
| `redshift-serverless:CreateNamespace` | Create a Redshift Serverless namespace. This permission is used to provision a logical container for database objects during the scanning of serverless Redshift environments. | Redshift Serverless resources, only if the request adds the `managed_by: paloaltonetworks` tag |
| `redshift-serverless:CreateWorkgroup` | Create a Redshift Serverless workgroup. This provisions the compute resources required to process data within a namespace, enabling Cortex to run queries against serverless Redshift data. | Redshift Serverless resources, only if the request adds the `managed_by: paloaltonetworks` tag |
| `redshift-serverless:DeleteNamespace` | Delete a Redshift Serverless namespace. This permission is critical for cleanup. It allows Cortex to remove the logical container created for scanning, ensuring no empty or unused namespaces are left behind. | Redshift Serverless resources that have the `managed_by: paloaltonetworks` tag |
| `redshift-serverless:DeleteWorkgroup` | Delete a Redshift Serverless workgroup. This permission allows Cortex to de-provision the compute resources used for scanning, ensuring that the customer is not charged for unused serverless capacity. | Redshift Serverless resources that have the `managed_by: paloaltonetworks` tag |
| `redshift-serverless:GetCredentials` | Get database credentials. This allows Cortex to request temporary, secure credentials to connect to the Redshift Serverless database, enabling direct access for executing classification queries. | Redshift Serverless resources that have the `managed_by: paloaltonetworks` tag |
| `redshift-serverless:GetNamespace` | Get namespace details. This provides configuration information about a specific namespace, allowing Cortex to verify its settings and status before or after operations. | Redshift Serverless resources that have the `managed_by: paloaltonetworks` tag |
| `redshift-serverless:GetWorkgroup` | Get workgroup details. This retrieves configuration and status details for a workgroup, ensuring that the compute resources are available and correctly configured for scanning. | Redshift Serverless resources that have the `managed_by: paloaltonetworks` tag |
| `redshift-serverless:ListNamespaces` | List namespaces. This provides visibility into the existing Redshift Serverless namespaces, enabling Cortex to identify resources that need to be scanned or managed. | All resources |
| `redshift-serverless:ListTagsForResource` | List tags for a resource. This allows Cortex to view the tags associated with Redshift resources, which is essential for identifying assets managed by Palo Alto Networks and enforcing scope boundaries. | Redshift Serverless resources that have the `managed_by: paloaltonetworks` tag |
| `redshift-serverless:ListWorkgroups` | List workgroups. This allows Cortex to discover existing Redshift Serverless workgroups in the account to assess what compute resources are available or active. | All resources |
| `redshift-serverless:RestoreFromSnapshot` | Restore from snapshot. This permission allows Cortex to create a new namespace by restoring data from a backup snapshot. This enables analysis of historical data or safe testing without impacting the live database. | Redshift Serverless resources that have the `managed_by: paloaltonetworks` tag |
| `redshift-serverless:TagResource` | Tag a resource. This permission is used to apply tags to Redshift Serverless resources. Tagging is crucial for cost allocation, governance, and identifying resources that are safe to delete after scanning. | Redshift Serverless resources, only if the request adds the `managed_by: paloaltonetworks` tag |
