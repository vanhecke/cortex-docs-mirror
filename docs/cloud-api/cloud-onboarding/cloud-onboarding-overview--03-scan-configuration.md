# Cloud Onboarding API overview

Path: Cortex Cloud APIs > Cloud Onboarding > Cloud Onboarding API overview
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/cloud-onboarding-overview
Products: cortex-cloud
Part: 3 of 5
## Scan configuration

Security capabilities in `additional_capabilities` control which modules are provisioned for a cloud instance. Scan configuration controls how each provisioned module behaves, and is set at two levels.

| Level | Field | Set with | Read with |
| --- | --- | --- | --- |
| Instance | `scan_config` | `create_instance_template`, `create_instance`, `edit_instance`, `edit_manual_instance` | `get_edit_instance_details` |
| Account | `scan_config` | `bulk_set_account_scan_config`, `bulk_clear_account_scan_config` | `get_account_scan_config` |

An account inherits the instance configuration for every module it doesn't override. Provisioning a module is a prerequisite for enabling it, but the check works differently at each level:

* **Instance endpoints** — Setting `ads.enabled` or `dspm.enabled` to `true` requires `agentless_disk_scanning` or `data_security_posture_management` to be `true` in `additional_capabilities` in the same request. The capability stored on the instance isn't checked. If you omit `additional_capabilities` from an `edit_instance` request, enabling the module returns a validation error even when the capability is already active on the instance.
* **Account endpoints** — `bulk_set_account_scan_config` checks the capability stored on the instance. Enabling a module for an account requires the matching capability to be active on the instance.

Setting `enabled` to `false` never requires the capability.

### Modules

The following table describes what you can send in `scan_config` request bodies.

| Module | Security capability | `enabled` flag | Instance-level dimensions | Account-level dimensions |
| --- | --- | --- | --- | --- |
| `ads` | Agentless Disk Scanning (`agentless_disk_scanning`) | Required | `entities_scope`, `tags` | `tags` |
| `dspm` | Data Security Posture Management (`data_security_posture_management`) | Required | `entities_scope`, `regions` | `data_assets_classification_options` |
| `kspm` | Kubernetes Security (`kubernetes_security`) | Derived from capability | — | `tags` |
| `registry` | Registry Scanning (`registry_scanning`) | Derived from capability | — | `scope` |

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

| `disabled_reason` | Meaning |
| --- | --- |
| `NOT_PROVISIONED` | The capability isn't enabled in `additional_capabilities`. |
| `DISCOVERY_DISABLED` | The instance is in [onboard-only mode](#onboard-only-mode), so environment scanning is off. |
| `MODULE_SCANNING_DISABLED` | The capability is provisioned, but `enabled` is `false` for the module in the instance `scan_config`. |

### Scope dimensions

Each dimension uses the same `enabled` / `type` shape as `scope_modifications`. When `enabled` is `true`, `type` is required.

* **`tags`** — Narrows scanning to hosts or resources matching key-value tag rules. Provide the tags in `values`.
* **`regions`** — Narrows DSPM scanning to specific regions. Each value is validated against the region list for the CSP and partition.
* **`entities_scope`** — Narrows a module to a subset of cloud entities. Send only the identifier list valid for your CSP.

| CSP | Valid `entities_scope` identifier lists |
| --- | --- |
| AWS | `account_ids`, `organizational_unit_ids` |
| Azure | `subscription_ids`, `management_group_ids` |
| GCP | `project_ids`, `folder_ids` |
| OCI | `compartment_ids` |
| Alibaba Cloud | None. Identifier lists aren't supported. |
| IBM Cloud | None. Identifier lists aren't supported. |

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

| Field | Required | Description |
| --- | --- | --- |
| `name` | Yes | The data service name. Must match the name of this service in the instance default. |
| `enabled` | Yes | Whether data classification is enabled for the service. |
| `interval` | Yes | The scan interval for the service, in hours. Must be at least 1. |
| `dependent_services` | No | The dependent data services to classify together with this service. Each value must come from this service's `dependent_services` list in the instance default. |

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

| Field | Description |
| --- | --- |
| `enabled` | Set to `true` to enable audit log collection. |
| `collection_method` | `AUTOMATED` (Cortex sets up log infrastructure) or `CUSTOM` (use your existing setup). |
| `data_events` | AWS only, `AUTOMATED` method only. Set to `true` to include data-plane events. |
| `is_control_tower_byob` | AWS Organization scope only, `CUSTOM` method only. Set to `true` for Control Tower BYOB configurations. |
| `custom_collectors` | OCI only. Required when `collection_method: CUSTOM`. Provide a list of objects with `region`, `bucket_name`, and `compartment_ocid`. |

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

