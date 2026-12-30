# Cloud Onboarding API overview

Path: Cortex Cloud APIs > Cloud Onboarding > Cloud Onboarding API overview
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/cloud-onboarding-overview
Products: cortex-cloud
Part: 4 of 5
## Manual onboarding

Manual onboarding (the `MANUAL` provisioning method) lets you create the CSP resources that Cortex needs yourself, using your own tooling, pipelines, or governance processes, instead of deploying a Cortex-generated CloudFormation or Terraform template. Use it when your organization requires full control over IAM role creation, audit-log infrastructure, or resource naming.

> If you deployed a Cortex-generated template and the cloud instance stays pending, see [Manually connect a cloud instance](#manually-connect-a-cloud-instance).

**Supported CSPs:** AWS, Azure, and GCP only. OCI, Alibaba Cloud, and IBM Cloud do not support manual onboarding.

**Audit log collection method:** Manual onboarding always uses `collection_method: CUSTOM`. You must provide an existing S3 bucket (AWS), Event Hub (Azure), or equivalent log sink (GCP). Cortex does not create log infrastructure in manual mode.

This flow uses four API calls in sequence. Steps 2 and 3 involve work in your CSP environment between the API calls.

```
1. get_manual_connector_identifiers  →  obtain identifiers file
2. [CSP] Create resources            →  use identifiers section as reference
3. [CSP] Collect output values       →  populate manual_details section
4. create_instance                   →  finalize onboarding in Cortex
```

#### Step 1 — Generate the identifiers file

Call `POST /public_api/v1/cloud_onboarding/get_manual_connector_identifiers` with the same `cloud_provider`, `scope`, `scan_mode`, and security capabilities you intend to use for the instance.

The response contains a JSON object with two sections:

| Section | Contents |
| --- | --- |
| `identifiers` | Cortex-generated values to use when you create the CSP resources, such as the Cortex principal to trust (`OutpostRoleArn` for AWS) and, when audit logs are enabled, the federated audience and collector service account. The response doesn't include an external ID or the names of the roles and buckets to create. You choose those values. |
| `manual_details` | The fields to fill in and send to `create_instance`. Every value is returned as an empty string. The fields depend on the CSP, the scope, and the capabilities and audit log settings in the request. |

**Example request:**

```json
{
  "request_data": {
    "cloud_provider": "AWS",
    "scope": "ORGANIZATION",
    "scan_mode": "MANAGED",
    "collection_configuration": {
      "audit_logs": {
        "enabled": true,
        "collection_method": "CUSTOM"
      }
    },
    "additional_capabilities": {
      "agentless_disk_scanning": true
    }
  }
}
```

#### Step 2 — Create CSP resources

Create the required resources in your CSP. Use the values in the `identifiers` section where a resource needs a Cortex value.

**AWS**

Before you start, create an external ID, for example a UUID. Cortex doesn't generate one for manual onboarding. You add it to the trust policy of the Cortex Platform role and send it in `manual_details.external_id` in Step 4.

| Resource | What to configure |
| --- | --- |
| Cortex Platform IAM role | Choose a role name (the Cortex template default is `CortexPlatformRole`). In the trust policy, allow `sts:AssumeRole` for the `OutpostRoleArn` principal, with an `sts:ExternalId` condition set to your external ID. |
| Scanner role (if registry scanning, serverless scanning, or data security posture management is enabled) | Trust the principals in `ScannerRoleArn`, with the same `sts:ExternalId` condition. |
| CloudTrail S3 bucket (if audit logs are enabled) | Use your existing CloudTrail bucket. |
| CloudTrail SQS queue (if audit logs are enabled) | Create an SQS queue that receives the bucket's S3 event notifications. |
| CloudTrail read role (if audit logs are enabled) | Use `Audience` and `CollectorServiceAccountId` in the federated trust policy. |

> The role name in `OutpostRoleArn` can contain `gcp` (for example, `arn:aws:iam::<account_id>:role/gcp_saas_role`). This is expected for AWS. Use the value as returned.

**Azure**

| Resource | How to use the identifier |
| --- | --- |
| Cortex service principal | Already present in your tenant after admin consent |
| Custom roles | Create `Cortex-Platform-Base` and capability-specific roles (DSPM, ADS, Registry, Automation, KSPM) at the appropriate scope |
| User-Assigned Managed Identity (UAMI) | Required if audit logs are enabled; configure workload identity federation using `CollectorServiceAccountId` |
| Event Hub namespace and hub | Required if audit logs are enabled |

**GCP**

| Resource | How to use the identifier |
| --- | --- |
| Platform service account | Create and bind the Cortex platform service account with the required IAM roles |
| Scanner service account | Required if agentless disk scanning or registry scanning is enabled |
| Audit log sink | Required if audit logs are enabled |

#### Step 3 — Populate the `manual_details` section

After creating the CSP resources, retrieve the output values and populate the `manual_details` section of the identifiers file:

**AWS values to collect:**

| Field | When required | How to retrieve |
| --- | --- | --- |
| `account_id` | Always | `aws sts get-caller-identity --query Account --output text` |
| `role_arn` | Always | ARN of the Cortex Platform role: `aws iam get-role --role-name "${CORTEX_ROLE_NAME}" --query Role.Arn --output text` |
| `external_id` | Always | The external ID you created in Step 2 and added to the role's trust policy |
| `outpost_scanner_role_arn` | Registry scanning, serverless scanning, or data security posture management is enabled | ARN of the scanner role: `aws iam get-role --role-name "${SCANNER_ROLE_NAME}" --query Role.Arn --output text` |
| `cloudtrail_role` | Audit logs are enabled | ARN of the CloudTrail read role: `aws iam get-role --role-name "${LOGS_ROLE_NAME}" --query Role.Arn --output text` |
| `sqs_url` | Audit logs are enabled | `aws sqs get-queue-url --queue-name "${SQS_QUEUE_NAME}" --query QueueUrl --output text` |

The response also returns `organization_id` and `account_name`, plus `account_group` for `ACCOUNT_GROUP` scope.

**Azure values to collect:**

| Field | When required | How to retrieve |
| --- | --- | --- |
| `tenant_id` | Always | Azure portal → Microsoft Entra ID → Overview |
| `subscription_id` | `ACCOUNT` scope | Azure portal → Subscriptions |
| `management_group_id` | `ACCOUNT_GROUP` scope | Azure portal → Management groups |
| `resource_group_name`, `resource_group_location` | Agentless disk scanning or data security posture management is enabled | The resource group you created for the Cortex scanning resources |
| `ads_image_gallery_resource_id` | Agentless disk scanning is enabled | Resource ID of the Azure Compute Gallery you created |
| `eventhub_namespace`, `eventhub_name`, `eventhub_resource_group_name`, `azure_audit_eventhub_consumer_group_name` | Audit logs are enabled | The Event Hubs namespace, event hub, resource group, and consumer group you created |
| `storage_account_name` | Audit logs are enabled | The storage account you created for audit logs |
| `eventhub_audit_client_id` | Audit logs are enabled | Client ID of the user-assigned managed identity (UAMI) you created for audit logs |

**GCP values to collect:**

| Field | When required | How to retrieve |
| --- | --- | --- |
| `account_id` | Always | The project ID |
| `organization_id` | Always | `gcloud organizations list` |
| `service_account_email` | Always | Email of the platform service account you created |
| `outpost_scanner_service_account_email` | Registry scanning, serverless scanning, or data security posture management is enabled | Email of the scanner service account you created |
| `audit_service_account_email`, `audit_pubsub_subscription_id` | Audit logs are enabled | Email of the audit logs service account and ID of the Pub/Sub subscription you created |

The response also returns `account_group` for `ACCOUNT_GROUP` scope.

#### Step 4 — Create the instance

Call `POST /public_api/v1/cloud_onboarding/create_instance` with the same configuration used in Step 1, plus the completed `manual_details` object:

```json
{
  "request_data": {
    "cloud_provider": "AWS",
    "scope": "ORGANIZATION",
    "scan_mode": "MANAGED",
    "manual_details": {
      "account_id": "123456789012",
      "role_arn": "arn:aws:iam::123456789012:role/CortexPlatformRole-m-a-9992206592268",
      "external_id": "1d890e40-2f50-4e55-b9db-bcce534213a8",
      "sqs_url": "https://sqs.us-east-1.amazonaws.com/123456789012/cortex-cloudtrail-queue",
      "cloudtrail_role": "arn:aws:iam::123456789012:role/CortexCloudTrailRole"
    },
    "collection_configuration": {
      "audit_logs": {
        "enabled": true,
        "collection_method": "CUSTOM"
      }
    },
    "additional_capabilities": {
      "agentless_disk_scanning": true
    }
  }
}
```

A successful response returns the new instance ID. The instance is now active in Cortex Cloud.

***

### Editing a manually onboarded instance

To update the configuration of a manually onboarded instance:

1. **Inspect current state** — Call `POST /public_api/v1/cloud_onboarding/get_edit_instance_details` to retrieve the current configuration and any pending changes.
2. **Check available capabilities** — Optionally call `POST /public_api/v1/cloud_onboarding/resolve_connector_security_capabilities` to confirm which capabilities are valid for your CSP/scope/partition.
3. **Submit the edit** — Call `POST /public_api/v1/cloud_onboarding/edit_manual_instance` with the connector ID, updated configuration, and refreshed `manual_details`.
4. **Update CSP resources** — Re-create or update any CSP resources affected by the configuration change (for example, add a new IAM role if you enabled a new security capability).
5. **Mark as resolved** — Call `POST /public_api/v1/cloud_onboarding/manual_update_and_resolve` with the connector ID to clear the pending-update state in Cortex.

> **Immutable fields:** `scope`, `scan_mode`, and the root account identifier (for example, `account_id` for AWS) cannot be changed after onboarding. Delete the instance and create a new one to change these.

***

## Manually connect a cloud instance

When you onboard with a Cortex-generated authentication template (`create_instance_template`), the template notifies Cortex after you deploy it in your CSP, and Cortex creates the cloud instance automatically. If the notification doesn't reach Cortex, the cloud instance stays pending. This happens when your CSP environment is air-gapped or blocks outbound calls from the template, or when connectivity or firewall issues stop the notification. You can also choose to connect the instance yourself.

To connect the pending cloud instance, send the template output values to Cortex with the API. This is part of onboarding with a Cortex template. It's separate from [manual onboarding](#manual-onboarding), where you create the CSP resources yourself.

**Supported CSPs:** AWS, Azure, GCP, OCI, Alibaba Cloud, and IBM Cloud, for all scopes and partitions.

```
1. create_instance_template       →  create a pending cloud instance and download the template
2. [CSP] Deploy the template      →  record the template outputs
3. get_custom_template_fields     →  find out which output values to send
4. create_custom_connector        →  connect the cloud instance
```

#### Step 1 — Create the template

Call `POST /public_api/v1/cloud_onboarding/create_instance_template` with your onboarding settings. Cortex creates a pending cloud instance and returns a link to download the authentication template.

The ID of the pending cloud instance is the template ID that you use in the next steps. To find it, call `POST /public_api/v1/cloud_onboarding/get_instances` and look for the instance with status `PENDING`.

#### Step 2 — Deploy the template

Deploy the template in your CSP and record the template outputs after the deployment completes. If your environment blocks outbound calls from the template, remove the callback notification resource first. For example, in an AWS CloudFormation template, the callback is the custom resource that publishes the role details to Cortex.

#### Step 3 — Get the required fields

Call `POST /public_api/v1/cloud_onboarding/get_custom_template_fields` with the template ID:

```json
{
  "request_data": {
    "template_id": "8f3c2a91d4e64b7f9a1c5e2d7b0f4a63"
  }
}
```

The response lists every field set by the template. The fields returned depend on the CSP, scope, and security capabilities of the template. Each field has these properties:

| Property | Meaning |
| --- | --- |
| `name` | The key to use for the field in the `create_custom_connector` request. |
| `editable` | `true` if you must provide the value. `false` if Cortex sets the value; any value you send is ignored. See the exceptions below. |
| `scope` | Where to place the value in the request (see the next table). |
| `value` | The current or Cortex-defined value. `null` or empty means you must provide it. |
| `options` | The allowed values. Returned for the `provisioning_method` field only. |

> **Exceptions to `editable: false`:** `organization_id`, `resources_data.client_id`, and `resources_data.customer_object_id` are returned with `editable: false`, but `create_custom_connector` accepts them. If the field's `value` is `null` or empty, you must provide it. If the field has a value, Cortex uses that value and ignores the value you send.

Use the `scope` to decide where each value goes:

| `scope` | Where to place the value | Example |
| --- | --- | --- |
| Empty string (`""`) | At the root of `request_data` | `"account_id": "783764590904"` |
| `credentials` | In the `credentials` object | `"credentials": {"role_arn": "..."}` |
| `resources_data` | Directly in `resources_data` | `"resources_data": {"service_account_email": "..."}` |
| `resources_data.<module>` | In `resources_data`, nested by the scope path | `"resources_data": {"outpost_scanner": {"outpost_scanner_role_arn": "..."}}` |

> Module fields must be nested under their module key. If you send a module field without its module key, such as `"resources_data": {"sqs_url": "..."}`, the field is reported as missing.

**Fields by CSP**

The following table lists the base fields for each CSP and scope. Security capabilities add module-specific fields, such as `outpost_scanner_role_arn` or `sqs_url`, and Azure agentless disk scanning and DSPM add `resource_group_name`, `resource_group_location`, and `image_gallery_resource_id`. The response from `get_custom_template_fields` is always the source of truth for your template.

| CSP | Scope | Field | Where | Notes |
| --- | --- | --- | --- | --- |
| AWS | All | `account_id` | Root |  |
| AWS | All | `role_arn`, `external_id` | `credentials` |  |
| AWS | `ORGANIZATION` | `organization_id` | Root |  |
| AWS | `ACCOUNT_GROUP` | `account_group` | Root | OU ID |
| Azure | All | `organization_id` | Root | Tenant ID. Provide it if `value` is empty |
| Azure | All | `client_id` | `resources_data` | Provide it if `value` is empty |
| Azure | All | `customer_object_id` | `resources_data` | Service principal object ID. Not returned for every tenant. Provide it if `value` is empty |
| Azure | `ACCOUNT` | `account_id` | Root | Subscription ID |
| Azure | `ACCOUNT_GROUP` | `account_group` | Root | Management group ID |
| GCP | All | `account_id`, `organization_id` | Root |  |
| GCP | All | `service_account_email` | `resources_data` |  |
| GCP | `ACCOUNT_GROUP` | `account_group` | Root | Folder ID |
| OCI | `ORGANIZATION` | `organization_id` | Root |  |
| OCI | `ORGANIZATION` | `region_name` | `credentials` |  |
| OCI | `ORGANIZATION` | `cortex_policy`, `cortex_group` | `resources_data` |  |
| Alibaba Cloud | `ACCOUNT` | `account_id` | Root |  |
| Alibaba Cloud | `ACCOUNT` | `alibaba_region`, `ram_role_arn`, `oidc_provider_arn` | `resources_data` |  |
| IBM Cloud | `ACCOUNT` | `account_id` | Root |  |
| IBM Cloud | `ACCOUNT` | `service_id`, `api_key` | `resources_data` |  |

#### Step 4 — Connect the cloud instance

Call `POST /public_api/v1/cloud_onboarding/create_custom_connector` with the template ID, a provisioning method, a value for every field returned with `editable: true`, and a value for any `editable: false` exception from Step 3 that's returned with an empty `value`:

```json
{
  "request_data": {
    "template_id": "8f3c2a91d4e64b7f9a1c5e2d7b0f4a63",
    "provisioning_method": "CF",
    "organization_id": "r-d03p",
    "account_id": "783764590904",
    "account_name": "aws-prod-org",
    "credentials": {
      "role_arn": "arn:aws:iam::783764590904:role/CortexPlatformRole-m-o-9994395176702",
      "external_id": "320ee22d-a0dc-4104-a4ed-6b3b93e2b543"
    },
    "resources_data": {
      "audit_logs_without_cloud_trail": {
        "sqs_url": "https://sqs.us-east-1.amazonaws.com/783764590904/cortex-ct-logs-queue-783764590904-m-o-9994395176702",
        "role_arn": "arn:aws:iam::783764590904:role/cortex-logs-ingestion-access-m-o-9994395176702"
      },
      "outpost_scanner": {
        "outpost_scanner_role_arn": "arn:aws:iam::783764590904:role/CortexPlatformScannerRole-m-o-9994395176702"
      }
    }
  }
}
```

Set `provisioning_method` to the method you used to deploy the template. It must be one of the `options` returned for the `provisioning_method` field:

| CSP | Allowed values |
| --- | --- |
| AWS | `CF`, or `TF` for the `ACCOUNT` scope only |
| Azure | `TF`, `ARM` |
| GCP | `TF` |
| OCI | `TF` |
| Alibaba Cloud | `TF` |
| IBM Cloud | `TF` |

`MANUAL` isn't accepted and returns `400`.

A successful response returns the ID of the new cloud instance. If a required field is missing, the API returns `400` with a list of the missing fields.

***

### Editing a manually connected cloud instance

To apply a configuration change to a cloud instance that you connected with `create_custom_connector`:

1. **Submit the edit** — Call `POST /public_api/v1/cloud_onboarding/edit_instance` with the new configuration. Cortex generates an updated authentication template and marks the edit as pending.
2. **Deploy the updated template** — Deploy the updated template in your CSP. If your environment blocks outbound calls from the template, remove the callback notification resource first.
3. **Get the required fields** — Call `POST /public_api/v1/cloud_onboarding/get_custom_connector_fields` with the cloud instance ID. Fields that already exist on the cloud instance are returned with their current values and `editable: false`. Fields added by the edit, such as the outputs of a newly enabled security capability, are returned with `editable: true`.
4. **Apply the edit** — Call `POST /public_api/v1/cloud_onboarding/edit_custom_connector` with the cloud instance ID and a `resources_data` value for every editable field, nested by the scope path:

```json
{
  "request_data": {
    "id": "c71e4b9a2f3d48e6a5b0d9f1e2c7a384",
    "resources_data": {
      "outpost_scanner": {
        "outpost_scanner_role_arn": "arn:aws:iam::783764590904:role/CortexPlatformScannerRole-m-o-9994395176702"
      }
    }
  }
}
```

The provisioning method, credentials, and account details of the cloud instance don't change when you apply an edit. Both `get_custom_connector_fields` and `edit_custom_connector` return `422` if the cloud instance has no pending edit.

***

