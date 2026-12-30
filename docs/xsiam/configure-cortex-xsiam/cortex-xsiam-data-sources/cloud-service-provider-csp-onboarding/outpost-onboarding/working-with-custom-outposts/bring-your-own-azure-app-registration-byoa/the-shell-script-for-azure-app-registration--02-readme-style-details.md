# The shell script for Azure app registration

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with custom outposts > Bring your own Azure app registration (BYOA) > The shell script for Azure app registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: For Azure outposts with your own app registration (BYOA): run this helper shell script to create the app registration and, optionally, the scanner managed identities, and retrieve their IDs for the ou
Part: 2 of 4

## README-style details

The script supports the following modes:

| Mode | Flag | What it creates | What it delegates to the Terraform runner |
| --- | --- | --- | --- |
| A, app registration only | (default) | App registration and service principal | Ownership of the app registration |
| B, app registration and scanner identities | `--add-uamis` | All of Mode A, and the scanner User-Assigned Managed Identities (UAMIs) (`agentless`, `dspm`, `registry`, `serverless`, `proxy`) in a customer-owned resource group | App registration ownership and Managed Identity Contributor on the UAMI resource group |

Mode B additionally grants the BYO app registration's service principal the Managed Identity Operator role on the UAMI resource group, which Cortex's scanner-dispatcher needs at scan time to attach BYO UAMIs to scanner workload VMs. Without it, scans won't complete and stay stuck in Azure error `403 LinkedAuthorizationFailed`).

The script prints a `tfvars`-style block to `stdout`; you wll paste those values into the Cortex outpost onboarding UI to continue the deployment.

### Principals and permissions

The BYOA flow involves several principals with deliberately disjoint, least-privilege permission sets. There is no special "admin" role, whoever runs this script just needs the permissions listed below. The following table maps each principal to what it needs, who grants it, and at which scope.

| Principal | Permissions needed | Granted by | Scope |
| --- | --- | --- | --- |
| Terraform runner (human or CI service principal, the one running `terraform apply`) | Entra: Owner of this one app registration. Mode B also: Managed Identity Contributor on this one UAMI resource group. Sub: Whatever the outpost Terraform itself needs (typically Contributor on the monitored sub, out of scope for this script). | This script (`--tf-runner-object-id`) | The one app registration and, in Mode B, the one UAMI resource group |
| BYO app registration / service principal (non-human, created by this script) | Sub: Read and scan roles on the monitored sub (granted via the Cortex onboarding URL, out of scope for this script). Mode B also: Managed Identity Operator on the UAMI resource group (so the scanner-dispatcher can attach BYO UAMIs to scanner VMs). | This script grants Managed Identity Operator (Mode B only). Sub-level scan roles are granted via the onboarding URL after `terraform apply`. | UAMI resource group (this script) and monitored sub (onboarding URL) |
| Scanner UAMIs (non-human, created by this script in Mode B) | Sub: Workload roles on the monitored sub (granted by the outpost Terraform later, not by this script). FIC trust is set up by `terraform apply`. | `terraform apply` (FICs) and outpost Terraform modules (workload roles) | Monitored sub and resource groups |

#### Who runs this script vs. who runs Terraform

The following activities happen, possibly by different identities (they may be the same identity):

|  |  |
| --- | --- |
| Running this script | Terraform runner (`terraform apply`) |
| **Mode A** needs: Entra: Application Developer (or equivalent, see below) | **Mode A** gets: Owner on the app registration (granted by this script) |
| **Mode B** also needs: Azure RBAC on the UAMI resource group: Contributor and User Access Administrator (or Owner) | **Mode B** also gets: Managed Identity Contributor on the UAMI resource group (granted by this script) |

#### Why the split exists

The split reflects a least-privilege model that keeps powerful roles out of long-lived automation identities.

You typically don't want the Terraform runner (especially a CI service principal stored in a pipeline secret store) to hold tenant-wide Application Developer or sub-wide User Access Administrator. Those are powerful, broad roles. So the model is:

* The person running this script holds the powerful, tenant- or sub-scoped permissions, but only briefly, to run it once.
* The script translates those into narrow, resource-scoped grants on the Terraform runner: Owner of one app registration, Managed Identity Contributor on one resource group.
* The Terraform runner can then attach all FICs at `terraform apply` time, and reuse the same RBAC for every subsequent `apply` or `destroy`, without ever needing to be re-elevated.

The `--tf-runner-object-id` flag is the linchpin: It's how the script delegates app-registration ownership (and in Mode B, UAMI resource group write) to the Terraform runner. Get this wrong (wrong GUID, wrong tenant, wrong kind of ID) and `terraform apply` will fail with `Insufficient privileges` on the FIC resources. See [Troubleshooting](#troubleshooting).

#### How to identify each principal

Use the following commands to look up the object ID for each principal type.

| Principal | How to look it up |
| --- | --- |
| Terraform runner (user) | `az ad signed-in-user show --query id -o tsv` (run as that user) |
| Terraform runner (CI service principal) | `az ad sp show --id  --query id -o tsv` |
| BYO app registration service principal (after running this script) | `az ad sp show --id  --query id -o tsv` (returns `customer_sp_object_id`) |
| Scanner UAMIs (after running this script in Mode B) | `az identity show --name - --resource-group  --query id -o tsv` |

> **Note:** **Note**: `object_id` is not `client_id`. Both are GUIDs, both come back from `az`, and they are not interchangeable. The script validates the Terraform-runner GUID resolves to a real User or service principal in the current tenant and prints `tf-runner resolved as: user|service principal` on success. If you see `does not resolve to any user or service principal in this Azure AD tenant`, you almost certainly pasted a `client_id` or logged into the wrong tenant.

### Prerequisites

Before running the script, ensure the following tooling and identifiers are available.

* **Azure CLI** (`az`), logged in (`az login`) against the app registration's home tenant (usually the customer tenant, not necessarily the monitored-subscription tenant). For Mode B that tenant must also home the target subscription.
* **POSIX `sh`**: macOS, Linux, or Windows via Git Bash or WSL2.
* **object_id**: The GUID of the identity that will run `terraform apply`. See Usage below for how to look it up.

#### Required permissions

The permissions the script-runner needs depend on the mode you invoke.

**Mode A (app registration only):**

| Layer | Role | Why |
| --- | --- | --- |
| Entra | Application Developer (`cf1c38e5-3621-4004-a7cb-879624dced7c`) | Create app registrations and own or manage the ones you created. Covers `az ad app create`, `az ad sp create`, and `az ad app owner add`. |
| Azure RBAC | None | This mode never calls ARM. |

By default, any user can register applications, unless the tenant has set **Microsoft Entra ID > User settings > Users can register applications** to **No**. If so, an admin (Cloud Application Administrator, Application Administrator, or Global Administrator) must either flip the toggle, assign you Application Developer, or run the script for you.

Adding a service principal (vs. a user) as app registration Owner may additionally require the script-runner to hold the Application Administrator directory role.

**Mode B (`--add-uamis`), all of Mode A, and one of:**

* **Easy**: Contributor and User Access Administrator at subscription scope (or just Owner, which includes both).
* **Least-privilege**:
  1. Pre-create the UAMI resource group out-of-band.
  2. Grant the script-runner Managed Identity Contributor on that resource group.
  3. Grant the script-runner User Access Administrator on that resource group (so the script can grant the Terraform runner Managed Identity Contributor on the same resource group).

The Terraform-runner identity itself needs no special tenant-wide permissions. Being an Owner of this one app registration (Mode A) and Managed Identity Contributor on this one resource group (Mode B) is enough for it to attach all FICs.

#### What the script grants, and why

The script makes the following permission grants. Each is the minimum needed for a later stage of the BYOA flow to work, nothing is granted "just in case". Below is what each grant is, who receives it, and the concrete failure you'd hit without it.

| Grant | Recipient | Scope | Why it's needed | Symptom if missing |
| --- | --- | --- | --- | --- |
| App registration ownership | Terraform runner | The one app registration | Owners of an app registration can add and remove credentials on it. The Terraform runner attaches Federated Identity Credentials (FICs) to the app registration at apply time, federating Cortex's GCP service account into the app registration so Cortex can authenticate without a client secret. Only an Owner, or a directory admin, may write FICs. | `terraform apply` fails with `Insufficient privileges` when creating the `azuread_application_federated_identity_credential` resources. |
| Managed Identity Contributor (Mode B) | Terraform runner | The UAMI resource group | Each scanner UAMI needs a self-FIC, a federated credential on the UAMI itself, trusting Cortex's GCP service account. Writing a FIC onto a UAMI is a write operation on the UAMI resource, which this role grants. This is what lets the Terraform runner attach the UAMI FICs without being a sub-Owner. | `terraform apply` fails with `AuthorizationFailed` on the UAMI FIC or write operations. |
| Managed Identity Operator (Mode B) | BYO app registration's service principal | The UAMI resource group | At scan time, not apply time, Cortex's scanner-dispatcher, acting as the BYO app registration service principal, creates scanner workload VMs with a UAMI attached. Azure validates "may this principal attach this identity?" via `Microsoft.ManagedIdentity/userAssignedIdentities/assign/action`, which is exactly what Managed Identity Operator grants. For Cortex-managed UAMIs this is implicit. For BYO UAMIs in a customer-owned resource group it must be granted explicitly. | Scans get stuck in `error` state with Azure `403 LinkedAuthorizationFailed` on `.../userAssignedIdentities/assign/action`. |

Why these specific grants and not broader roles:

* App registration ownership instead of a directory role (for example, Application Administrator): Ownership is scoped to one app registration, so the Terraform runner can manage credentials on that single app and nothing else in the directory.
* Managed Identity Contributor instead of Contributor or Owner on the resource group: It grants UAMI CRUD (enough to write the self-FICs) but not unrelated resource or role-assignment powers.
* Managed Identity Operator instead of Contributor on the resource group: It grants only the `assign/action` the scanner-dispatcher needs to attach UAMIs to VMs, not the ability to modify the UAMIs themselves.

> **What the script does not grant:** No Microsoft Graph application permissions on the home tenant (the app registration never authenticates to itself), no admin consent on the monitored tenant (done later via the Cortex onboarding flow), and no sub-level scan or workload roles on the app registration or UAMIs (those are granted by the outpost Terraform or onboarding flow, not here).

### Usage

Run the script with the arguments that match the mode you want, as shown below.

Look up the `object_id` (not the `client_id`) of the Terraform runner:

```sh
# User identity
az ad signed-in-user show --query id -o tsv

# Service principal (CI/CD)
az ad sp show --id <sp-client-id> --query id -o tsv
```

#### Mode A, app registration only

This mode creates the app registration and its service principal, and adds the Terraform runner as Owner.

```sh
./setup-byo-app-registration.sh \
  --app-name <APP_DISPLAY_NAME> \
  --tf-runner-object-id <GUID> \
  [--copy-to-clipboard]
```

Example:

```sh
./setup-byo-app-registration.sh \
  --app-name cortex-scan-platform-my-subscription \
  --tf-runner-object-id 12345678-1234-1234-1234-123456789abc
```

#### Mode B, app registration and scanner identities

This mode does everything Mode A does, and additionally creates the scanner UAMIs in a customer-owned resource group and grants the roles Mode B requires.

```sh
./setup-byo-app-registration.sh \
  --app-name <APP_DISPLAY_NAME> \
  --tf-runner-object-id <GUID> \
  --add-uamis \
  --uami-subscription <SUB-ID> \
  --uami-resource-group <RG-NAME> \
  --uami-location <REGION> \
  [--uami-name-prefix <PREFIX>] \
  [--copy-to-clipboard]
```

Example:

```sh
./setup-byo-app-registration.sh \
  --app-name cortex-scan-platform-my-subscription \
  --tf-runner-object-id 12345678-1234-1234-1234-123456789abc \
  --add-uamis \
  --uami-subscription 3ee44654-9e52-41a0-82ca-f5d5956452d6 \
  --uami-resource-group cortex-outpost-rg \
  --uami-location australiaeast
```

#### Flags

The following flags are supported.

| Flag | Description |
| --- | --- |
| `--app-name ` | Required. Display name of the new app registration. Must be unique in the tenant. |
| `--tf-runner-object-id ` | Required. Object ID of the user or service principal that will run `terraform apply`. Added as Owner of the app registration. With `--add-uamis`, also granted Managed Identity Contributor on the UAMI resource group. |
| `--add-uamis` | Enable Mode B. Requires `--uami-subscription`, `--uami-resource-group`, and `--uami-location`. |
| `--uami-subscription ` | Mode B. Azure subscription ID where the UAMIs will be created. |
| `--uami-resource-group ` | Mode B. Resource group that will hold the UAMIs. Created if it doesn't exist. |
| `--uami-location ` | Mode B. Azure region for the resource group and UAMIs, for example `australiaeast` or `eastus`. |
| `--uami-name-prefix ` | Mode B, optional. Prefix for UAMI names. Default: `cortex`. Each UAMI is named `-`, for example `cortex-agentless`. |
| `--copy-to-clipboard` | Also copy the `tfvars` output to the system clipboard. Auto-detects `pbcopy`, `wl-copy`, `xclip`, `xsel`, or `clip.exe`. |
| `--rollback --app-client-id  [--uami-* ...]` | Manually delete a previously created app registration and service principal, and Mode B UAMIs. See Rollback. |
| `-h`, `--help` | Show usage. |

#### Output

The script separates data from diagnostics so that its output can be piped or redirected.

The `tfvars` lines are written to `stdout`; all diagnostics go to `stderr`, so the output is pipe-safe.

Mode A:

```hcl
app_registration_mode  = "customer_managed"
customer_app_client_id = "<APP_ID>"
customer_sp_object_id  = "<SP_OBJECT_ID>"
```

Mode B:

```hcl
app_registration_mode       = "customer_managed"
customer_app_client_id      = "<APP_ID>"
customer_sp_object_id       = "<SP_OBJECT_ID>"
uami_mode                   = "customer_managed"
customer_uami_agentless_id  = "<UAMI_ARM_ID>"
customer_uami_dspm_id       = "<UAMI_ARM_ID>"
customer_uami_registry_id   = "<UAMI_ARM_ID>"
customer_uami_serverless_id = "<UAMI_ARM_ID>"
customer_uami_proxy_id      = "<UAMI_ARM_ID>"
```

Paste these values into the Cortex outpost onboarding UI to continue the deployment. The UI drives the Terraform run that attaches the Federated Identity Credentials.

In Mode B, Terraform creates all Federated Identity Credentials (on the app registration and as UAMI self-FICs). No manual `az federated-credential create` commands are required.

Once the deployment completes, follow the Cortex onboarding flow to grant admin consent in the monitored tenant.

### Rollback

The script supports both automatic rollback on failure and a manual rollback path.

On failure the script auto-rolls-back: An `EXIT` trap removes anything it created in this run (role assignments, UAMIs, app registration, in reverse order).

Manually, after a successful run:

```sh
# Mode A
./setup-byo-app-registration.sh --rollback --app-client-id <APP_ID>

# Mode B (also deletes the scanner UAMIs; the resource group itself is
# left intact since it may pre-exist and be shared with other workloads)
./setup-byo-app-registration.sh --rollback \
  --app-client-id <APP_ID> \
  --uami-subscription <SUB> \
  --uami-resource-group <RG> \
  --uami-name-prefix <PREFIX>   # only if you used a non-default prefix
```

> **Note:** **Note**: If you've already run `terraform apply`, run `terraform destroy` first, otherwise the app registration or UAMIs disappear while Terraform still tracks FICs on them, causing drift on the next plan.
>
> **Note:** However, keep in mind that `terraform destroy` can fail if ephemeral scan resources (VMs, disks, snapshots, NICs) remain in the outpost resource group. If this occurs, manually delete the lingering resources (or the entire resource group) in the Azure portal, rerun `terraform destroy`, and follow the cleanup steps in the outpost module README. Additionally, to prevent accidental deletion, always keep your customer-created User-Assigned Managed Identities (UAMIs) in a separate, customer-owned resource group; any UAMIs placed in the outpost resource group will be wiped during destruction.

