---
tags:
  - cortex-xsiam
---

# Cloud Onboarding API overview

Public APIs for onboarding cloud service providers (CSPs) to Cortex XSIAM and managing the resulting cloud instances.

**Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

***

## What you can do with these APIs

* **Cloud instance management** — Create a cloud instance in pending state and download the authentication template to deploy in your CSP. Get details on existing cloud instances, and enable, disable, delete, or edit them.
* **Cloud account management** — Manage accounts within a cloud instance. A single cloud instance can contain multiple cloud accounts. Get, enable, or disable accounts within an instance, and set, retrieve, or clear the scan configuration of individual accounts.
* **Manual onboarding** — Create the CSP resources that Cortex needs yourself, instead of deploying a Cortex-generated template, and create the cloud instance from them.
* **Manually connect a cloud instance** — Connect a pending cloud instance yourself when the authentication template you deployed can't notify Cortex.
* **Outpost management** — Create or edit outpost templates, including the regions where outposts are deployed.
* **General** — Utility endpoints for listing supported regions and retrieving outpost IDs.

***

## CSP reference

The table below summarizes every per-CSP constraint in one place. Detailed notes follow for fields that need more explanation.

|                                   | AWS                    | Azure                 | GCP                   | OCI                 | Alibaba Cloud        | IBM Cloud            |
| --------------------------------- | ---------------------- | --------------------- | --------------------- | ------------------- | -------------------- | -------------------- |
| **`cloud_provider` value**        | `AWS`                  | `AZURE`               | `GCP`                 | `OCI`               | `ALIBABA_CLOUD`      | `IBM_CLOUD`          |
| **Partitions**                    | `COMMERCIAL`, `GOV`¹   | `COMMERCIAL`, `GOV`¹  | `COMMERCIAL`, `GOV`¹  | `COMMERCIAL` only   | `COMMERCIAL` only    | `COMMERCIAL` only    |
| **Scopes**                        | All three              | All three             | All three             | `ORGANIZATION` only | `ACCOUNT` only       | `ACCOUNT` only       |
| **Scan modes**                    | `MANAGED`, `OUTPOST`   | `MANAGED`, `OUTPOST`  | `MANAGED`, `OUTPOST`² | `MANAGED` only      | `MANAGED` only       | `MANAGED` only       |
| **`account_details`**             | Not used               | Required³             | Not used              | Not used            | Not used             | Not used             |
| **`collection_configuration`**    | Required               | Required              | Required              | Required            | Must not be provided | Must not be provided |
| **Audit log `collection_method`** | `AUTOMATED`, `CUSTOM`  | `AUTOMATED`, `CUSTOM` | Not required          | `CUSTOM` only⁴      | N/A                  | N/A                  |
| **Account-level scope filter**    | `accounts`             | `subscriptions`       | `projects`            | `compartments`      | Not supported        | Not supported        |
| **Org-level scope filter**        | `organizational_units` | `management_groups`   | `folders`             | Not supported       | Not supported        | Not supported        |

> ¹ `GOV` requires a FedRAMP-certified Cortex tenant.\
> ² GCP `GOV` supports both cloud scan (`MANAGED`) and outpost scan (`OUTPOST`).\
> ³ `account_details.organization_id` must be the Azure tenant ID (UUID format).\
> ⁴ OCI requires `collection_method: CUSTOM` and a `custom_collectors` list (region, bucket name, compartment OCID per entry).

***

## Onboarding concepts

### Cloud partitions

Select the partition that matches your environment. AWS (GovCloud), Azure (Azure Government), and GCP (Assured Workloads) support the `GOV` partition. All other CSPs use `COMMERCIAL` only.

GCP Assured Workloads regions use the same names as commercial GCP regions.

### Scope

The scope defines which accounts Cortex XSIAM monitors. Use your CSP's organizational hierarchy to onboard accounts individually or collectively.

| Scope               | AWS                 | Azure            | GCP          | OCI     | Alibaba Cloud | IBM Cloud |
| ------------------- | ------------------- | ---------------- | ------------ | ------- | ------------- | --------- |
| Entire organization | Organization        | Tenant           | Organization | Tenancy | —             | —         |
| Group of accounts   | Organizational Unit | Management Group | Folder       | —       | —             | —         |
| Single account      | Account             | Subscription     | Project      | —       | Account       | Account   |

**OCI:** Only tenancy-level (organization) onboarding is supported. **Alibaba Cloud:** Only single-account onboarding is supported. Create a separate cloud instance for each account. **IBM Cloud:** Only single-account onboarding is supported. Create a separate cloud instance for each account.

> You cannot expand the scope of a cloud instance after deployment. Start with the broadest anticipated scope and use account or region exclusions to narrow it.

### Scan mode

* **`MANAGED`** (cloud scan, recommended) — Scanning runs on Cortex-managed infrastructure in the Cortex XSIAM environment. No additional setup is needed.
* **`OUTPOST`** (outpost scan) — Scanning runs on an outpost that you deploy in a dedicated CSP account. Each CSP account can host only one outpost. Requires additional permissions and may incur additional cloud costs. Set `scan_env_id` to the outpost ID (retrieved from `POST /public_api/v1/cloud_onboarding/get_outposts`).

OCI, Alibaba Cloud, and IBM Cloud support `MANAGED` only.

### Scope filters

Use `scope_modifications` to limit which regions or accounts Cortex XSIAM monitors within the deployed scope. Each filter object has the same shape:

```json
{
  "enabled": true,
  "type": "INCLUDE" | "EXCLUDE",
  "<filter_field>": ["<id1>", "<id2>"]
}
```

Set `enabled: false` (or omit the object) to apply no filter. When `enabled: true`, `type` and the ID list are required.

**Account and OU filters** narrow which accounts are scanned within the deployed scope. The field name varies by CSP:

| Filter        | AWS                    | Azure               | GCP        | OCI            | Alibaba Cloud | IBM Cloud     |
| ------------- | ---------------------- | ------------------- | ---------- | -------------- | ------------- | ------------- |
| Account-level | `accounts`             | `subscriptions`     | `projects` | `compartments` | Not supported | Not supported |
| Org-level     | `organizational_units` | `management_groups` | `folders`  | Not supported  | Not supported | Not supported |

**Region filters** (`regions`) are supported for all CSPs and use the same `enabled` / `type` / `regions` shape.

**OU filters are recursive.** Selecting or excluding an OU node applies to all accounts beneath it in the hierarchy. For example, excluding one OU that contains 170 accounts excludes all 170 with a single ID.

#### Combining OU and account filters

You can enable both an OU filter and an account filter at the same time, but both must use the same mode — either both `INCLUDE` or both `EXCLUDE`. Mixing modes is not supported and returns a validation error at onboarding.

When both filters are active:

* **Both set to INCLUDE** — the result is a union. Cortex XSIAM monitors all accounts that fall under the included OUs, plus any individually included accounts.
* **Both set to EXCLUDE** — the result is an intersection of exclusions. Cortex XSIAM excludes any account that is either under an excluded OU or in the excluded accounts list.

Excluded accounts are not scanned and are removed from the asset inventory after the next account discovery cycle runs. Until then, they remain temporarily visible on the Cloud Instances page and in the asset inventory.

> Exclusions do not remove onboarding resources already deployed in your CSP, and do not stop data sources that operate at the parent scope (such as audit log collection) from continuing to collect data.

### Onboard-only mode

Use onboard-only mode to stagger scanning across your environment. You onboard the cloud instance first and start environment scanning later, for example after you decide which accounts to scan.

1. Call `create_instance_template` with `scope_modifications.onboard_only_mode` set to `true`, and deploy the template in your CSP.
2. When you're ready to scan, call `edit_instance` with `onboard_only_mode` set to `false`. In the same request, set the account and organizational filters to the accounts you want to scan.

```json
"scope_modifications": {
  "organizational_units": { "enabled": true, "type": "INCLUDE", "organizational_unit_ids": ["ou-ab12-xxxxxxxx"] },
  "accounts": { "enabled": true, "type": "INCLUDE", "account_ids": ["123456789012"] },
  "regions": { "enabled": false },
  "onboard_only_mode": false
}
```

While the instance is in onboard-only mode:

* Only the root account of the instance (for example, the AWS management account) is added, and it's disabled. Cortex doesn't discover the other accounts in scope.
* Every security capability is disabled. In `get_instance_details`, provisioned scan modules report `disabled_reason: DISCOVERY_DISABLED`.
* `enable_disable_account` requests have no effect.

When you set `onboard_only_mode` to `false`, Cortex enables the instance accounts, runs account discovery with your account and organizational filters, runs a permission check, and starts scanning with the provisioned security capabilities. If the same edit changes capabilities that require an updated template, scanning starts after you deploy the updated template.

> Onboard-only mode is one-way. After you set `onboard_only_mode` to `false`, you can't set it back to `true`.
>
> Omitting `onboard_only_mode` is the same as setting it to `false`. Because `edit_instance` requires `scope_modifications`, any edit of an onboard-only instance starts scanning unless the request includes `"onboard_only_mode": true`.

***

## Security capabilities

Security capabilities are configured in `additional_capabilities`. All fields default to `false`. Permissions, Discovery Engine, and Identity Security are always enabled and cannot be disabled.

| Capability                              | API field                          | AWS | Azure          | GCP | OCI | Alibaba Cloud | IBM Cloud⁵ |
| --------------------------------------- | ---------------------------------- | --- | -------------- | --- | --- | ------------- | ---------- |
| Permissions                             | _(always on)_                      | Yes | Yes            | Yes | Yes | Yes           | Yes        |
| Discovery Engine                        | _(always on)_                      | Yes | Yes            | Yes | Yes | Yes           | Yes        |
| Identity Security                       | _(always on)_                      | Yes | Yes            | Yes | Yes | No            | No         |
| Audit Logs                              | `collection_configuration`⁶        | Yes | Yes            | Yes | Yes | No            | No         |
| Agentless Disk Scanning                 | `agentless_disk_scanning`          | Yes | Yes            | Yes | Yes | Yes           | No         |
| Data Security Posture Mgmt              | `data_security_posture_management` | Yes | Yes / No (GOV) | Yes | Yes | No            | No         |
| Registry Scanning                       | `registry_scanning`⁷               | Yes | Yes            | Yes | Yes | No            | No         |
| Serverless Scanning                     | `serverless_scanning`              | Yes | Yes            | Yes | No  | No            | No         |
| XSIAM Analytics                         | `xsiam_analytics`                  | Yes | Yes            | Yes | No  | No            | No         |
| Kubernetes Security                     | `kubernetes_security`              | Yes | Yes            | Yes | No  | No            | No         |
| Secret Security Posture and Correlation | `asset_discovery_key_vault`        | No  | Yes            | No  | No  | No            | No         |
| Automation                              | `automation`⁸                      | Yes | Yes            | Yes | No  | No            | No         |

> ⁵ IBM Cloud supports posture management (CSPM) only. `additional_capabilities` is optional, and every value must be `false` or omitted.\
> ⁶ Audit Logs are configured via `collection_configuration.audit_logs.enabled`, not `additional_capabilities`. For AWS with `collection_method: AUTOMATED`, the `data_events` boolean is also required.\
> ⁷ When `registry_scanning: true`, `registry_scanning_options` is also required. When `false`, omit `registry_scanning_options`.\
> ⁸ When `automation: true`, `automation_log_level` is also required. Valid values: `OFF`, `Debug`, `Verbose`.

### GOV partition restrictions

When `cloud_partition` is `GOV`:

* **Azure:** DSPM is not available. Setting `data_security_posture_management: true` returns a validation error.
* **AWS and GCP:** All capabilities marked Yes in the table above are available, including DSPM.

### OCI license restrictions

| License               | Allowed additional capabilities                                                    |
| --------------------- | ---------------------------------------------------------------------------------- |
| Standard              | `agentless_disk_scanning`, `registry_scanning`, `data_security_posture_management` |
| XSIAM Enterprise Plus | None — all must be `false`                                                         |

### Azure least-privilege deployment

For Azure `ORGANIZATION` (tenant) and `ACCOUNT_GROUP` (management group) scopes, the authentication template deploys a per-subscription Azure Policy, its managed identity, and the per-subscription resource group that the policy creates only when at least one of these capabilities is `true`:

* `agentless_disk_scanning`
* `data_security_posture_management`
* `kubernetes_security`
* `asset_discovery_key_vault`

If you select only posture management (CSPM), the template doesn't deploy the policy, its managed identity, or the resource group. The policy is never deployed for Entra ID only onboarding.

`asset_discovery_key_vault` (Secret Security Posture and Correlation in the Cortex UI) grants Cortex read access to Azure Key Vault keys, certificates, and key rotation policies for asset discovery. Azure cloud instances that were onboarded before this field was introduced keep their Key Vault access and have `asset_discovery_key_vault` set to `true`.

***

## Scan configuration

Security capabilities in `additional_capabilities` control which modules are provisioned for a cloud instance. Scan configuration controls how each provisioned module behaves, and is set at two levels.

| Level    | Field         | Set with                                                                               | Read with                   |
| -------- | ------------- | -------------------------------------------------------------------------------------- | --------------------------- |
| Instance | `scan_config` | `create_instance_template`, `create_instance`, `edit_instance`, `edit_manual_instance` | `get_edit_instance_details` |
| Account  | `scan_config` | `bulk_set_account_scan_config`, `bulk_clear_account_scan_config`                       | `get_account_scan_config`   |

An account inherits the instance configuration for every module it doesn't override. Provisioning a module is a prerequisite for enabling it, but the check works differently at each level:

* **Instance endpoints** — Setting `ads.enabled` or `dspm.enabled` to `true` requires `agentless_disk_scanning` or `data_security_posture_management` to be `true` in `additional_capabilities` in the same request. The capability stored on the instance isn't checked. If you omit `additional_capabilities` from an `edit_instance` request, enabling the module returns a validation error even when the capability is already active on the instance.
* **Account endpoints** — `bulk_set_account_scan_config` checks the capability stored on the instance. Enabling a module for an account requires the matching capability to be active on the instance.

Setting `enabled` to `false` never requires the capability.

### Modules

The following table describes what you can send in `scan_config` request bodies.

| Module     | Security capability                                                   | `enabled` flag          | Instance-level dimensions   | Account-level dimensions             |
| ---------- | --------------------------------------------------------------------- | ----------------------- | --------------------------- | ------------------------------------ |
| `ads`      | Agentless Disk Scanning (`agentless_disk_scanning`)                   | Required                | `entities_scope`, `tags`    | `tags`                               |
| `dspm`     | Data Security Posture Management (`data_security_posture_management`) | Required                | `entities_scope`, `regions` | `data_assets_classification_options` |
| `kspm`     | Kubernetes Security (`kubernetes_security`)                           | Derived from capability | —                           | `tags`                               |
| `registry` | Registry Scanning (`registry_scanning`)                               | Derived from capability | —                           | `scope`                              |

On writes, the `kspm` and `registry` modules carry no `enabled` flag, and sending one returns a validation error. Their activation follows the instance capability. You can't send `kspm` or `registry` in an instance-level `scan_config`. The `entities_scope` and `regions` dimensions are instance-level only and can't be set per account. The reverse applies to `data_assets_classification_options`: the instance read endpoints return it, but you can set it only per account. See [DSPM data classification per account](#dspm-data-classification-per-account).

### Reading scan configuration

The read endpoints return more fields than the write endpoints accept, so the response shapes differ from the request bodies.

**`get_account_scan_config`** returns the account's effective configuration:

* All four modules (`ads`, `dspm`, `kspm`, and `registry`) are always returned.
* Every module includes its effective `enabled` value, including `kspm` and `registry`. For those two modules, `enabled` is derived from the instance capability.
* `dspm` can include `data_assets_classification_options`, the effective data classification settings.
* A top-level `is_overridden` flag is always returned. It's `true` when the account overrides at least one module.
* `environment` is one of `NONE`, `DEVELOPMENT`, `STAGING`, `TESTING`, or `PRODUCTION`.

```json
{
  "reply": {
    "environment": "PRODUCTION",
    "scan_config": {
      "ads": {
        "enabled": true,
        "tags": {
          "enabled": true,
          "type": "EXCLUDE",
          "values": [{ "key": "env", "value": "prod" }]
        }
      },
      "dspm": { "enabled": false },
      "kspm": { "enabled": true },
      "registry": { "enabled": true },
      "is_overridden": true
    }
  }
}
```

**`get_edit_instance_details`** returns the instance configuration in `fields.scan_config`:

* `kspm` and `registry` are returned with only their capability-derived `enabled` value.
* `dspm` can include `data_assets_classification_options`.
* `dspm.regions` is always returned. When no region filter is set, it defaults to `{ "type": "EXCLUDE", "values": [] }` with no `enabled` key.
* `entities_scope` is returned only when one is set.

**`get_instance_details`** reports why a scan module is disabled. For the `ADS`, `DSPM`, `KUBERNETES_SECURITY`, and `REGISTRY` entries in `security_capabilities`, the response includes `disabled_reason` when the capability is disabled for one of these reasons:

| `disabled_reason`          | Meaning                                                                                               |
| -------------------------- | ----------------------------------------------------------------------------------------------------- |
| `NOT_PROVISIONED`          | The capability isn't enabled in `additional_capabilities`.                                            |
| `DISCOVERY_DISABLED`       | The instance is in [onboard-only mode](#onboard-only-mode), so environment scanning is off.           |
| `MODULE_SCANNING_DISABLED` | The capability is provisioned, but `enabled` is `false` for the module in the instance `scan_config`. |

### Scope dimensions

Each dimension uses the same `enabled` / `type` shape as `scope_modifications`. When `enabled` is `true`, `type` is required.

* **`tags`** — Narrows scanning to hosts or resources matching key-value tag rules. Provide the tags in `values`.
* **`regions`** — Narrows DSPM scanning to specific regions. Each value is validated against the region list for the CSP and partition.
* **`entities_scope`** — Narrows a module to a subset of cloud entities. Send only the identifier list valid for your CSP.

| CSP           | Valid `entities_scope` identifier lists    |
| ------------- | ------------------------------------------ |
| AWS           | `account_ids`, `organizational_unit_ids`   |
| Azure         | `subscription_ids`, `management_group_ids` |
| GCP           | `project_ids`, `folder_ids`                |
| OCI           | `compartment_ids`                          |
| Alibaba Cloud | None. Identifier lists aren't supported.   |
| IBM Cloud     | None. Identifier lists aren't supported.   |

Sending an identifier list that isn't valid for the CSP returns a validation error.

### Setting account scan configuration

Use `POST /public_api/v1/cloud_onboarding/bulk_set_account_scan_config` to apply one configuration to many accounts of the same instance. Each module section you send fully replaces that account's existing override for that module. Modules you omit are left untouched.

```json
{
  "request_data": {
    "instance_id": "e3294d92e7764074aaff98f3db7eb588",
    "account_ids": ["783764579631", "783764579632"],
    "scan_config": {
      "ads": {
        "enabled": true,
        "tags": {
          "enabled": true,
          "type": "EXCLUDE",
          "values": [{ "key": "env", "value": "sandbox" }]
        }
      },
      "dspm": { "enabled": false }
    }
  }
}
```

An account value is stored as an override only when it differs from the instance configuration. If you send the same `enabled`, `tags`, or `scope` value as the instance, the account keeps inheriting that value from the instance. As a result:

* Setting `enabled` to `false` excludes an account that the instance includes.
* Setting `enabled` to `true` doesn't include an account that the instance `entities_scope` excludes. The account stays excluded.

To remove overrides instead of replacing them, call `POST /public_api/v1/cloud_onboarding/bulk_clear_account_scan_config`. This clears every module override for the listed accounts so they inherit the instance configuration.

Both bulk endpoints accept a maximum of 500 account IDs per request, remove duplicate IDs before processing, and reject blank or whitespace-only IDs. Each operation is all-or-nothing: validation runs once up front, and if any account fails nothing is written.

Only one bulk account scan configuration operation can run against a given instance at a time. A concurrent `bulk_set_account_scan_config` or `bulk_clear_account_scan_config` request isn't queued. It fails immediately with HTTP 400. Instance edits, such as `edit_instance`, don't take this lock.

### DSPM data classification per account

Use `dspm.data_assets_classification_options` in `bulk_set_account_scan_config` to enable or disable data classification for each data service on the listed accounts. The map is keyed by data service ID. Service IDs vary by CSP and instance.

The map you send replaces the account's whole classification map, so you can't send only the services you want to change. To build the request:

1. Call `get_account_scan_config` for one of the accounts.
2. Copy `scan_config.dspm.data_assets_classification_options` from the response as is.
3. Change `enabled` or `interval` for the services you need.
4. Send the whole map back in `bulk_set_account_scan_config`.

```json
{
  "request_data": {
    "instance_id": "e3294d92e7764074aaff98f3db7eb588",
    "account_ids": ["783764579631", "783764579632"],
    "scan_config": {
      "dspm": {
        "enabled": true,
        "data_assets_classification_options": {
          "MYSQL": { "name": "MySQL", "enabled": false, "interval": 672 },
          "S3_BUCKET": { "name": "S3 Bucket", "enabled": true, "interval": 12 }
        }
      }
    }
  }
}
```

This example is for an instance whose default map has only `MYSQL` and `S3_BUCKET`. Each service entry accepts these fields:

| Field                | Required | Description                                                                                                                                                     |
| -------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`               | Yes      | The data service name. Must match the name of this service in the instance default.                                                                             |
| `enabled`            | Yes      | Whether data classification is enabled for the service.                                                                                                         |
| `interval`           | Yes      | The scan interval for the service, in hours. Must be at least 1.                                                                                                |
| `dependent_services` | No       | The dependent data services to classify together with this service. Each value must come from this service's `dependent_services` list in the instance default. |

The request returns HTTP 400 if:

* The map doesn't list exactly the data services in the instance default. A missing or extra service fails the request.
* A service's `name` doesn't match the instance default.
* A `dependent_services` value isn't in that service's `dependent_services` list in the instance default.
* The instance has no default classification map.

A missing required field, an `interval` below 1, or an unknown field returns a validation error.

The map is stored as an account override only when it differs from the instance default. If it matches the instance default, or differs only in `dependent_services`, the account keeps inheriting the instance map. If you send the `dspm` block without `data_assets_classification_options`, the account inherits the instance map.

***

## Outposts

An outpost is a scan environment that you deploy in a dedicated account in your CSP. Cloud instances with `scan_mode: OUTPOST` run their scanning on the outpost.

1. **Create the outpost template** — Call `POST /public_api/v1/cloud_onboarding/create_outpost_template` with `cloud_provider`, `cloud_partition`, and optionally `custom_resources_tags` and `regions`. Deploy the returned template in your CSP.
2. **Get the outpost ID** — Call `POST /public_api/v1/cloud_onboarding/get_outposts`.
3. **Use the outpost** — Set `scan_mode: OUTPOST` and `scan_env_id` to the outpost ID when you create or edit a cloud instance.

**Regions:** Use `regions` to deploy the outpost in selected regions only. If you omit `regions`, the outpost is deployed in all supported regions. Each value must be a valid region for the `cloud_provider` and `cloud_partition`. Get the valid values from `POST /public_api/v1/cloud_onboarding/list_regions`. An empty list, duplicate regions, or invalid regions return a validation error.

```json
{
  "request_data": {
    "cloud_provider": "AWS",
    "cloud_partition": "COMMERCIAL",
    "custom_resources_tags": [{ "key": "managed_by", "value": "paloaltonetworks" }],
    "regions": ["us-east-1", "eu-west-1"]
  }
}
```

**Editing an outpost:** Call `POST /public_api/v1/cloud_onboarding/edit_outpost` with the outpost `id`, `custom_resources_tags`, and optionally `regions`. A `regions` list replaces the current list. If you omit `regions`, the current regions are kept. After you change the tags or regions, deploy the updated outpost template in your CSP.

**GCP Gov outpost:** To scan GCP Assured Workloads with outpost scan, deploy an outpost with `cloud_provider: GCP` and `cloud_partition: GOV` in a dedicated GCP account. Then set `scan_mode: OUTPOST` and `scan_env_id` to the outpost ID when you onboard. When you edit the instance with `edit_instance`, pass the outpost ID in `scan_env_id`.

***

## Audit log collection

When enabled, audit logs power real-time threat detection, near-real-time asset discovery, and investigation context. Configure audit logs in `collection_configuration.audit_logs`.

| Field                   | Description                                                                                                                          |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `enabled`               | Set to `true` to enable audit log collection.                                                                                        |
| `collection_method`     | `AUTOMATED` (Cortex sets up log infrastructure) or `CUSTOM` (use your existing setup).                                               |
| `data_events`           | AWS only, `AUTOMATED` method only. Set to `true` to include data-plane events.                                                       |
| `is_control_tower_byob` | AWS Organization scope only, `CUSTOM` method only. Set to `true` for Control Tower BYOB configurations.                              |
| `custom_collectors`     | OCI only. Required when `collection_method: CUSTOM`. Provide a list of objects with `region`, `bucket_name`, and `compartment_ocid`. |

***

## Custom resource tags

Use `custom_resources_tags` to apply key-value tags to all resources the authentication template creates in your CSP. The `managed_by: paloaltonetworks` tag is added by default and cannot be removed.

***

## Regions

The `scope_modifications.regions` field is required for all CSPs. To retrieve the valid region list for a given provider and partition, call:

```
POST /public_api/v1/cloud_onboarding/list_regions
```

GOV regions are separate from commercial regions, except for GCP:

* **AWS GOV:** `us-gov-east-1`, `us-gov-west-1`
* **Azure GOV:** `usgovarizona`, `usgovtexas`, `usgovvirginia`, `global`
* **GCP GOV:** Same region names as commercial GCP.

***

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

| Section          | Contents                                                                                                                                                                                                                                                                                                                                         |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `identifiers`    | Cortex-generated values to use when you create the CSP resources, such as the Cortex principal to trust (`OutpostRoleArn` for AWS) and, when audit logs are enabled, the federated audience and collector service account. The response doesn't include an external ID or the names of the roles and buckets to create. You choose those values. |
| `manual_details` | The fields to fill in and send to `create_instance`. Every value is returned as an empty string. The fields depend on the CSP, the scope, and the capabilities and audit log settings in the request.                                                                                                                                            |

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

| Resource                                                                                                 | What to configure                                                                                                                                                                                                     |
| -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cortex Platform IAM role                                                                                 | Choose a role name (the Cortex template default is `CortexPlatformRole`). In the trust policy, allow `sts:AssumeRole` for the `OutpostRoleArn` principal, with an `sts:ExternalId` condition set to your external ID. |
| Scanner role (if registry scanning, serverless scanning, or data security posture management is enabled) | Trust the principals in `ScannerRoleArn`, with the same `sts:ExternalId` condition.                                                                                                                                   |
| CloudTrail S3 bucket (if audit logs are enabled)                                                         | Use your existing CloudTrail bucket.                                                                                                                                                                                  |
| CloudTrail SQS queue (if audit logs are enabled)                                                         | Create an SQS queue that receives the bucket's S3 event notifications.                                                                                                                                                |
| CloudTrail read role (if audit logs are enabled)                                                         | Use `Audience` and `CollectorServiceAccountId` in the federated trust policy.                                                                                                                                         |

> The role name in `OutpostRoleArn` can contain `gcp` (for example, `arn:aws:iam::<account_id>:role/gcp_saas_role`). This is expected for AWS. Use the value as returned.

**Azure**

| Resource                              | How to use the identifier                                                                                                    |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Cortex service principal              | Already present in your tenant after admin consent                                                                           |
| Custom roles                          | Create `Cortex-Platform-Base` and capability-specific roles (DSPM, ADS, Registry, Automation, KSPM) at the appropriate scope |
| User-Assigned Managed Identity (UAMI) | Required if audit logs are enabled; configure workload identity federation using `CollectorServiceAccountId`                 |
| Event Hub namespace and hub           | Required if audit logs are enabled                                                                                           |

**GCP**

| Resource                 | How to use the identifier                                                       |
| ------------------------ | ------------------------------------------------------------------------------- |
| Platform service account | Create and bind the Cortex platform service account with the required IAM roles |
| Scanner service account  | Required if agentless disk scanning or registry scanning is enabled             |
| Audit log sink           | Required if audit logs are enabled                                              |

#### Step 3 — Populate the `manual_details` section

After creating the CSP resources, retrieve the output values and populate the `manual_details` section of the identifiers file:

**AWS values to collect:**

| Field                      | When required                                                                          | How to retrieve                                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `account_id`               | Always                                                                                 | `aws sts get-caller-identity --query Account --output text`                                                          |
| `role_arn`                 | Always                                                                                 | ARN of the Cortex Platform role: `aws iam get-role --role-name "${CORTEX_ROLE_NAME}" --query Role.Arn --output text` |
| `external_id`              | Always                                                                                 | The external ID you created in Step 2 and added to the role's trust policy                                           |
| `outpost_scanner_role_arn` | Registry scanning, serverless scanning, or data security posture management is enabled | ARN of the scanner role: `aws iam get-role --role-name "${SCANNER_ROLE_NAME}" --query Role.Arn --output text`        |
| `cloudtrail_role`          | Audit logs are enabled                                                                 | ARN of the CloudTrail read role: `aws iam get-role --role-name "${LOGS_ROLE_NAME}" --query Role.Arn --output text`   |
| `sqs_url`                  | Audit logs are enabled                                                                 | `aws sqs get-queue-url --queue-name "${SQS_QUEUE_NAME}" --query QueueUrl --output text`                              |

The response also returns `organization_id` and `account_name`, plus `account_group` for `ACCOUNT_GROUP` scope.

**Azure values to collect:**

| Field                                                                                                             | When required                                                          | How to retrieve                                                                     |
| ----------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `tenant_id`                                                                                                       | Always                                                                 | Azure portal → Microsoft Entra ID → Overview                                        |
| `subscription_id`                                                                                                 | `ACCOUNT` scope                                                        | Azure portal → Subscriptions                                                        |
| `management_group_id`                                                                                             | `ACCOUNT_GROUP` scope                                                  | Azure portal → Management groups                                                    |
| `resource_group_name`, `resource_group_location`                                                                  | Agentless disk scanning or data security posture management is enabled | The resource group you created for the Cortex scanning resources                    |
| `ads_image_gallery_resource_id`                                                                                   | Agentless disk scanning is enabled                                     | Resource ID of the Azure Compute Gallery you created                                |
| `eventhub_namespace`, `eventhub_name`, `eventhub_resource_group_name`, `azure_audit_eventhub_consumer_group_name` | Audit logs are enabled                                                 | The Event Hubs namespace, event hub, resource group, and consumer group you created |
| `storage_account_name`                                                                                            | Audit logs are enabled                                                 | The storage account you created for audit logs                                      |
| `eventhub_audit_client_id`                                                                                        | Audit logs are enabled                                                 | Client ID of the user-assigned managed identity (UAMI) you created for audit logs   |

**GCP values to collect:**

| Field                                                         | When required                                                                          | How to retrieve                                                                        |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `account_id`                                                  | Always                                                                                 | The project ID                                                                         |
| `organization_id`                                             | Always                                                                                 | `gcloud organizations list`                                                            |
| `service_account_email`                                       | Always                                                                                 | Email of the platform service account you created                                      |
| `outpost_scanner_service_account_email`                       | Registry scanning, serverless scanning, or data security posture management is enabled | Email of the scanner service account you created                                       |
| `audit_service_account_email`, `audit_pubsub_subscription_id` | Audit logs are enabled                                                                 | Email of the audit logs service account and ID of the Pub/Sub subscription you created |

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

A successful response returns the new instance ID. The instance is now active in Cortex XSIAM.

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

| Property   | Meaning                                                                                                                          |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `name`     | The key to use for the field in the `create_custom_connector` request.                                                           |
| `editable` | `true` if you must provide the value. `false` if Cortex sets the value; any value you send is ignored. See the exceptions below. |
| `scope`    | Where to place the value in the request (see the next table).                                                                    |
| `value`    | The current or Cortex-defined value. `null` or empty means you must provide it.                                                  |
| `options`  | The allowed values. Returned for the `provisioning_method` field only.                                                           |

> **Exceptions to `editable: false`:** `organization_id`, `resources_data.client_id`, and `resources_data.customer_object_id` are returned with `editable: false`, but `create_custom_connector` accepts them. If the field's `value` is `null` or empty, you must provide it. If the field has a value, Cortex uses that value and ignores the value you send.

Use the `scope` to decide where each value goes:

| `scope`                   | Where to place the value                      | Example                                                                      |
| ------------------------- | --------------------------------------------- | ---------------------------------------------------------------------------- |
| Empty string (`""`)       | At the root of `request_data`                 | `"account_id": "783764590904"`                                               |
| `credentials`             | In the `credentials` object                   | `"credentials": {"role_arn": "..."}`                                         |
| `resources_data`          | Directly in `resources_data`                  | `"resources_data": {"service_account_email": "..."}`                         |
| `resources_data.<module>` | In `resources_data`, nested by the scope path | `"resources_data": {"outpost_scanner": {"outpost_scanner_role_arn": "..."}}` |

> Module fields must be nested under their module key. If you send a module field without its module key, such as `"resources_data": {"sqs_url": "..."}`, the field is reported as missing.

**Fields by CSP**

The following table lists the base fields for each CSP and scope. Security capabilities add module-specific fields, such as `outpost_scanner_role_arn` or `sqs_url`, and Azure agentless disk scanning and DSPM add `resource_group_name`, `resource_group_location`, and `image_gallery_resource_id`. The response from `get_custom_template_fields` is always the source of truth for your template.

| CSP           | Scope           | Field                                                 | Where            | Notes                                                                                      |
| ------------- | --------------- | ----------------------------------------------------- | ---------------- | ------------------------------------------------------------------------------------------ |
| AWS           | All             | `account_id`                                          | Root             |                                                                                            |
| AWS           | All             | `role_arn`, `external_id`                             | `credentials`    |                                                                                            |
| AWS           | `ORGANIZATION`  | `organization_id`                                     | Root             |                                                                                            |
| AWS           | `ACCOUNT_GROUP` | `account_group`                                       | Root             | OU ID                                                                                      |
| Azure         | All             | `organization_id`                                     | Root             | Tenant ID. Provide it if `value` is empty                                                  |
| Azure         | All             | `client_id`                                           | `resources_data` | Provide it if `value` is empty                                                             |
| Azure         | All             | `customer_object_id`                                  | `resources_data` | Service principal object ID. Not returned for every tenant. Provide it if `value` is empty |
| Azure         | `ACCOUNT`       | `account_id`                                          | Root             | Subscription ID                                                                            |
| Azure         | `ACCOUNT_GROUP` | `account_group`                                       | Root             | Management group ID                                                                        |
| GCP           | All             | `account_id`, `organization_id`                       | Root             |                                                                                            |
| GCP           | All             | `service_account_email`                               | `resources_data` |                                                                                            |
| GCP           | `ACCOUNT_GROUP` | `account_group`                                       | Root             | Folder ID                                                                                  |
| OCI           | `ORGANIZATION`  | `organization_id`                                     | Root             |                                                                                            |
| OCI           | `ORGANIZATION`  | `region_name`                                         | `credentials`    |                                                                                            |
| OCI           | `ORGANIZATION`  | `cortex_policy`, `cortex_group`                       | `resources_data` |                                                                                            |
| Alibaba Cloud | `ACCOUNT`       | `account_id`                                          | Root             |                                                                                            |
| Alibaba Cloud | `ACCOUNT`       | `alibaba_region`, `ram_role_arn`, `oidc_provider_arn` | `resources_data` |                                                                                            |
| IBM Cloud     | `ACCOUNT`       | `account_id`                                          | Root             |                                                                                            |
| IBM Cloud     | `ACCOUNT`       | `service_id`, `api_key`                               | `resources_data` |                                                                                            |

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

| CSP           | Allowed values                             |
| ------------- | ------------------------------------------ |
| AWS           | `CF`, or `TF` for the `ACCOUNT` scope only |
| Azure         | `TF`, `ARM`                                |
| GCP           | `TF`                                       |
| OCI           | `TF`                                       |
| Alibaba Cloud | `TF`                                       |
| IBM Cloud     | `TF`                                       |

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

## IBM Cloud onboarding

IBM Cloud supports the `ACCOUNT` scope and the `MANAGED` scan mode only, and has no additional security capabilities. The IBM Cloud authentication template is a Terraform template that doesn't send its outputs back to Cortex. You always complete IBM Cloud onboarding by [manually connecting the cloud instance](#manually-connect-a-cloud-instance):

1. **Create the template** — Call `POST /public_api/v1/cloud_onboarding/create_instance_template` with `cloud_provider: IBM_CLOUD`, `scope: ACCOUNT`, and `scan_mode: MANAGED`. Don't include `collection_configuration`.
2. **Deploy the template** — Run the Terraform template in your IBM Cloud account with an API key that has administrator access. The template creates a Service ID, the custom roles and read-only access policies that Cortex needs, and a Service ID API key.
3. **Get the required fields** — Call `POST /public_api/v1/cloud_onboarding/get_custom_template_fields` with the template ID.
4. **Create the cloud instance** — Call `POST /public_api/v1/cloud_onboarding/create_custom_connector` with the template outputs:

```json
{
  "request_data": {
    "template_id": "8f3c2a91d4e64b7f9a1c5e2d7b0f4a63",
    "provisioning_method": "TF",
    "account_id": "a1b2c3d4e5f60718293a4b5c6d7e8f90",
    "resources_data": {
      "service_id": "ServiceId-1a2b3c4d-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
      "api_key": "<api_key output>"
    }
  }
}
```

### Rotating the IBM Cloud API key

1. Call `POST /public_api/v1/cloud_onboarding/edit_instance` with the cloud instance ID and `edit_api_key: true`. Cortex generates an updated template that issues a new API key. `edit_api_key` is accepted for IBM Cloud only.
2. Deploy the updated template in your IBM Cloud account.
3. Call `POST /public_api/v1/cloud_onboarding/get_custom_connector_fields` with the cloud instance ID. The `api_key` field is returned with `editable: true`.
4. Call `POST /public_api/v1/cloud_onboarding/edit_custom_connector` with the new key in `resources_data.api_key`.

***

## Pending cloud instances

A pending cloud instance is created when you call the onboard endpoint but before the generated authentication template is deployed in your CSP. A single pending instance can produce multiple cloud instances that share the same configuration. Pending instances are automatically removed after 30 days.

You can exclude pending cloud instances from the `/public_api/v1/cloud_onboarding/get_instances` response by using the following filter in conjunction with any other filters you want to apply:

```json
"filter":{
  "AND":[
  { 
    "SEARCH_FIELD": "STATUS",
    "SEARCH_TYPE": "NEQ",
    "SEARCH_VALUE": "PENDING"
   }
  ]
}
```

***

### Deleting a manually-onboarded pending cloud instance

When you call the onboarding or edit endpoints, Cortex generates a pending cloud instance. If you need to remove a specific pending cloud instance (for example, because it was generated with incorrect settings), call `POST /public_api/v1/cloud_onboarding/delete_instance_template` with the instance ID.

Deleting a pending cloud instance does not delete the cloud instance itself, nor does it remove any resources already deployed in your CSP. To remove the cloud instance, use `POST /public_api/v1/cloud_onboarding/delete_instance`.
