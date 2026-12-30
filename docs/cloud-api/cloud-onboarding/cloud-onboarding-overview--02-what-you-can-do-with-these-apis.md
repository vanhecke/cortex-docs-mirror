# Cloud Onboarding API overview

Path: Cortex Cloud APIs > Cloud Onboarding > Cloud Onboarding API overview
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/cloud-onboarding-overview
Products: cortex-cloud
Part: 2 of 5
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

****`cloud_provider` value****
- AWS: `AWS`
- Azure: `AZURE`
- GCP: `GCP`
- OCI: `OCI`
- Alibaba Cloud: `ALIBABA_CLOUD`
- IBM Cloud: `IBM_CLOUD`

****Partitions****
- AWS: `COMMERCIAL`, `GOV`¹
- Azure: `COMMERCIAL`, `GOV`¹
- GCP: `COMMERCIAL`, `GOV`¹
- OCI: `COMMERCIAL` only
- Alibaba Cloud: `COMMERCIAL` only
- IBM Cloud: `COMMERCIAL` only

****Scopes****
- AWS: All three
- Azure: All three
- GCP: All three
- OCI: `ORGANIZATION` only
- Alibaba Cloud: `ACCOUNT` only
- IBM Cloud: `ACCOUNT` only

****Scan modes****
- AWS: `MANAGED`, `OUTPOST`
- Azure: `MANAGED`, `OUTPOST`
- GCP: `MANAGED`, `OUTPOST`²
- OCI: `MANAGED` only
- Alibaba Cloud: `MANAGED` only
- IBM Cloud: `MANAGED` only

****`account_details`****
- AWS: Not used
- Azure: Required³
- GCP: Not used
- OCI: Not used
- Alibaba Cloud: Not used
- IBM Cloud: Not used

****`collection_configuration`****
- AWS: Required
- Azure: Required
- GCP: Required
- OCI: Required
- Alibaba Cloud: Must not be provided
- IBM Cloud: Must not be provided

****Audit log `collection_method`****
- AWS: `AUTOMATED`, `CUSTOM`
- Azure: `AUTOMATED`, `CUSTOM`
- GCP: Not required
- OCI: `CUSTOM` only⁴
- Alibaba Cloud: N/A
- IBM Cloud: N/A

****Account-level scope filter****
- AWS: `accounts`
- Azure: `subscriptions`
- GCP: `projects`
- OCI: `compartments`
- Alibaba Cloud: Not supported
- IBM Cloud: Not supported

****Org-level scope filter****
- AWS: `organizational_units`
- Azure: `management_groups`
- GCP: `folders`
- OCI: Not supported
- Alibaba Cloud: Not supported
- IBM Cloud: Not supported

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

The scope defines which accounts Cortex Cloud monitors. Use your CSP's organizational hierarchy to onboard accounts individually or collectively.

**Entire organization**
- AWS: Organization
- Azure: Tenant
- GCP: Organization
- OCI: Tenancy
- Alibaba Cloud: —
- IBM Cloud: —

**Group of accounts**
- AWS: Organizational Unit
- Azure: Management Group
- GCP: Folder
- OCI: —
- Alibaba Cloud: —
- IBM Cloud: —

**Single account**
- AWS: Account
- Azure: Subscription
- GCP: Project
- OCI: —
- Alibaba Cloud: Account
- IBM Cloud: Account

**OCI:** Only tenancy-level (organization) onboarding is supported. **Alibaba Cloud:** Only single-account onboarding is supported. Create a separate cloud instance for each account. **IBM Cloud:** Only single-account onboarding is supported. Create a separate cloud instance for each account.

> You cannot expand the scope of a cloud instance after deployment. Start with the broadest anticipated scope and use account or region exclusions to narrow it.

### Scan mode

* **`MANAGED`** (cloud scan, recommended) — Scanning runs on Cortex-managed infrastructure in the Cortex Cloud environment. No additional setup is needed.
* **`OUTPOST`** (outpost scan) — Scanning runs on an outpost that you deploy in a dedicated CSP account. Each CSP account can host only one outpost. Requires additional permissions and may incur additional cloud costs. Set `scan_env_id` to the outpost ID (retrieved from `POST /public_api/v1/cloud_onboarding/get_outposts`).

OCI, Alibaba Cloud, and IBM Cloud support `MANAGED` only.

### Scope filters

Use `scope_modifications` to limit which regions or accounts Cortex Cloud monitors within the deployed scope. Each filter object has the same shape:

```json
{
  "enabled": true,
  "type": "INCLUDE" | "EXCLUDE",
  "<filter_field>": ["<id1>", "<id2>"]
}
```

Set `enabled: false` (or omit the object) to apply no filter. When `enabled: true`, `type` and the ID list are required.

**Account and OU filters** narrow which accounts are scanned within the deployed scope. The field name varies by CSP:

**Account-level**
- AWS: `accounts`
- Azure: `subscriptions`
- GCP: `projects`
- OCI: `compartments`
- Alibaba Cloud: Not supported
- IBM Cloud: Not supported

**Org-level**
- AWS: `organizational_units`
- Azure: `management_groups`
- GCP: `folders`
- OCI: Not supported
- Alibaba Cloud: Not supported
- IBM Cloud: Not supported

**Region filters** (`regions`) are supported for all CSPs and use the same `enabled` / `type` / `regions` shape.

**OU filters are recursive.** Selecting or excluding an OU node applies to all accounts beneath it in the hierarchy. For example, excluding one OU that contains 170 accounts excludes all 170 with a single ID.

#### Combining OU and account filters

You can enable both an OU filter and an account filter at the same time, but both must use the same mode — either both `INCLUDE` or both `EXCLUDE`. Mixing modes is not supported and returns a validation error at onboarding.

When both filters are active:

* **Both set to INCLUDE** — the result is a union. Cortex Cloud monitors all accounts that fall under the included OUs, plus any individually included accounts.
* **Both set to EXCLUDE** — the result is an intersection of exclusions. Cortex Cloud excludes any account that is either under an excluded OU or in the excluded accounts list.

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

**Permissions**
- API field: _(always on)_
- AWS: Yes
- Azure: Yes
- GCP: Yes
- OCI: Yes
- Alibaba Cloud: Yes
- IBM Cloud⁵: Yes

**Discovery Engine**
- API field: _(always on)_
- AWS: Yes
- Azure: Yes
- GCP: Yes
- OCI: Yes
- Alibaba Cloud: Yes
- IBM Cloud⁵: Yes

**Identity Security**
- API field: _(always on)_
- AWS: Yes
- Azure: Yes
- GCP: Yes
- OCI: Yes
- Alibaba Cloud: No
- IBM Cloud⁵: No

**Audit Logs**
- API field: `collection_configuration`⁶
- AWS: Yes
- Azure: Yes
- GCP: Yes
- OCI: Yes
- Alibaba Cloud: No
- IBM Cloud⁵: No

**Agentless Disk Scanning**
- API field: `agentless_disk_scanning`
- AWS: Yes
- Azure: Yes
- GCP: Yes
- OCI: Yes
- Alibaba Cloud: Yes
- IBM Cloud⁵: No

**Data Security Posture Mgmt**
- API field: `data_security_posture_management`
- AWS: Yes
- Azure: Yes / No (GOV)
- GCP: Yes
- OCI: Yes
- Alibaba Cloud: No
- IBM Cloud⁵: No

**Registry Scanning**
- API field: `registry_scanning`⁷
- AWS: Yes
- Azure: Yes
- GCP: Yes
- OCI: Yes
- Alibaba Cloud: No
- IBM Cloud⁵: No

**Serverless Scanning**
- API field: `serverless_scanning`
- AWS: Yes
- Azure: Yes
- GCP: Yes
- OCI: No
- Alibaba Cloud: No
- IBM Cloud⁵: No

**XSIAM Analytics**
- API field: `xsiam_analytics`
- AWS: Yes
- Azure: Yes
- GCP: Yes
- OCI: No
- Alibaba Cloud: No
- IBM Cloud⁵: No

**Kubernetes Security**
- API field: `kubernetes_security`
- AWS: Yes
- Azure: Yes
- GCP: Yes
- OCI: No
- Alibaba Cloud: No
- IBM Cloud⁵: No

**Secret Security Posture and Correlation**
- API field: `asset_discovery_key_vault`
- AWS: No
- Azure: Yes
- GCP: No
- OCI: No
- Alibaba Cloud: No
- IBM Cloud⁵: No

**Automation**
- API field: `automation`⁸
- AWS: Yes
- Azure: Yes
- GCP: Yes
- OCI: No
- Alibaba Cloud: No
- IBM Cloud⁵: No

> ⁵ IBM Cloud supports posture management (CSPM) only. `additional_capabilities` is optional, and every value must be `false` or omitted.\
> ⁶ Audit Logs are configured via `collection_configuration.audit_logs.enabled`, not `additional_capabilities`. For AWS with `collection_method: AUTOMATED`, the `data_events` boolean is also required.\
> ⁷ When `registry_scanning: true`, `registry_scanning_options` is also required. When `false`, omit `registry_scanning_options`.\
> ⁸ When `automation: true`, `automation_log_level` is also required. Valid values: `OFF`, `Debug`, `Verbose`.

### GOV partition restrictions

When `cloud_partition` is `GOV`:

* **Azure:** DSPM is not available. Setting `data_security_posture_management: true` returns a validation error.
* **AWS and GCP:** All capabilities marked Yes in the table above are available, including DSPM.

### OCI license restrictions

| License | Allowed additional capabilities |
| --- | --- |
| Standard | `agentless_disk_scanning`, `registry_scanning`, `data_security_posture_management` |
| XSIAM Enterprise Plus | None — all must be `false` |

### Azure least-privilege deployment

For Azure `ORGANIZATION` (tenant) and `ACCOUNT_GROUP` (management group) scopes, the authentication template deploys a per-subscription Azure Policy, its managed identity, and the per-subscription resource group that the policy creates only when at least one of these capabilities is `true`:

* `agentless_disk_scanning`
* `data_security_posture_management`
* `kubernetes_security`
* `asset_discovery_key_vault`

If you select only posture management (CSPM), the template doesn't deploy the policy, its managed identity, or the resource group. The policy is never deployed for Entra ID only onboarding.

`asset_discovery_key_vault` (Secret Security Posture and Correlation in the Cortex UI) grants Cortex read access to Azure Key Vault keys, certificates, and key rotation policies for asset discovery. Azure cloud instances that were onboarded before this field was introduced keep their Key Vault access and have `asset_discovery_key_vault` set to `true`.

***

